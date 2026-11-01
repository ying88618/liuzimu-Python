# Agent 加固：设计决策记录

> 这份文档不是 API 说明，而是**每个决策为什么这么做、不这么做会怎样**。
> 四个功能：结构化 trace、硬停止、重复动作检测、跨轮上下文压缩。
>
> 标注约定：**【实测】** 在 Codespaces 真实链路跑过；**【单测】** 只有单元测试覆盖；
> **【推断】** 基于代码/机制分析，未直接复现。

---

## 0. 总览

| 功能 | 挂载点 | 核心文件 | 状态 |
|---|---|---|---|
| 结构化 trace | `wrap_model_call` + `wrap_tool_call` | `core/trace.py`、`core/mw/trace.py` | 【实测】 |
| 硬停止·步数 | `ModelCallLimitMiddleware` 子类 | `core/mw/limits.py` | 【实测】 |
| 硬停止·工具次数 | `ToolCallLimitMiddleware` | `core/mw/limits.py` | 【单测】 |
| 硬停止·token | 自建 `after_model` | `core/mw/limits.py` | 【实测】 |
| 硬停止·墙钟 | `api/chat.py` 的 `asyncio.timeout` | `api/chat.py` | 【实测】 |
| 重复动作检测 | `wrap_tool_call` 短路 | `core/mw/limits.py` | 【单测】 |
| 跨轮上下文压缩 | 读历史前预处理 | `core/summary.py`、`core/memory.py` | 【实测】 |

测试规模：161 个（`pytest tests`）。

---

## 1. 总体架构

```
                    chat.py（唯一能发 SSE 的地方）
                       │  await maybe_summarize()   ← 跨轮压缩
                       │  asyncio.timeout(WALL_CLOCK)← 墙钟
                       ▼
        ┌──────────── agent.astream(stream_mode="messages") ────────────┐
        │  TraceMiddleware            ← 最外层：记录一切                  │
        │   ├─ StepLimitMiddleware    ← before_model：超限 jump_to=end    │
        │   ├─ ToolCallLimitMiddleware← after_model：超限给模型提示        │
        │   ├─ TokenBudgetMiddleware  ← after_model：超限 jump_to=end     │
        │   └─ RepeatActionMiddleware ← wrap_tool_call：超限直接短路       │
        └──────────────────────────────────────────────────────────────┘
                       │
                       ▼
             RunContext（每请求一个共享对象）
             request_id / step / 用量 / stop_reason / 重复计数
```

**两条数据通道**：

1. **观测**：中间件 → `trace_event()` → 异步队列 → `traces/YYYY-MM-DD.jsonl`
2. **控制**：中间件写 `RunContext.stop_reason` → `chat.py` 读出来发 `truncated` 事件

**一条铁律**：中间件能"停"，但发不了 SSE；`chat.py` 能发事件，但不知道为何而停。
两者之间只有一个通道 —— `RunContext.stop_reason`。

---

## 2. 结构化 trace

### 做法

- 事件粒度：`run_start` / `model_end` / `tool_end` / `tool_error` / `model_error` /
  `tool_blocked` / `wall_clock_exceeded` / `run_end`
- 落盘：`asyncio.Queue` → 后台 task → `asyncio.to_thread` 批量追加，按天切文件
- 入参脱敏：`args_len` + `args_sha1` + 前 80 字符预览（工具入参是用户描述的症状文本）

### 三条设计约束

| 约束 | 后果 |
|---|---|
| 不阻塞事件循环 | 钩子里同步 `open().write()` 会让整个 SSE 流卡顿 |
| 队列满就丢（并计数） | 观测系统的正确失败方式是静默降级，不是拖垮业务 |
| 退出前必须 flush | `run_end` 常常是最后一条，也是最需要的一条（`main.py` 的 lifespan 负责） |

### 坑：ContextVar 的写入不跨 task 回流

`asyncio.create_task` 复制的是 context 的**映射**。LangGraph 把每个节点（含中间件钩子）
跑在独立 task 里，于是：

| 变量 | 谁写 → 谁读 | 结果 |
|---|---|---|
| `request_id` | 父 task → 子 task | 正常（继承） |
| `step` | 子 task → 子 task | **每个钩子都从 0 开始，永远是 1** |
| `stop_reason` | 子 task → 父 task | **写了读不到** |

**修法**：多个 ContextVar 收成一个可变 dataclass，只 `set` 一次引用，之后只改字段。
子任务拿到的是同一块内存，改动对父任务可见。

前提写死在注释里：**读改写之间不能有 `await`**（单线程 asyncio 下才无竞态）。

【实测】修复后 trace 里 `step` 为 `1,2,3,4,5`；修复前会是 `1,1,1,1,1`。

---

## 3. 硬停止

### 3.1 三个上限的分工

| 上限 | 类型 | 触发后 | 默认值 |
|---|---|---|---|
| `MAX_MODEL_CALLS` | 行为约束 | 跳 end，返回部分结果 | 6 |
| `MAX_TOOL_CALLS` | 行为约束 | 给模型一条提示，**继续运行** | 8 |
| `MAX_TOTAL_TOKENS` | 成本保险 | 跳 end，返回部分结果 | 20000 |
| `WALL_CLOCK_S` | 总时长兜底 | 取消流，返回部分结果 | 90 |

**为什么工具上限用 `continue`**：硬中断的产物是"正在为您检索…"，而 `continue` 的产物是
一个带不确定性的结论 —— 后者对用户有用得多。

**为什么 token 上限只是兜底**：6 次调用 × ~2300 token ≈ 13800 < 20000，
正常情况下先撞步数上限。两者职责不同，不该并列比较。

### 3.2 为什么子类必须重加 `@hook_config`

`create_agent` 检查的是 `类.钩子.__can_jump_to__` 这个**类属性**。
子类覆写 `before_model` / `after_model` 后若不重加装饰器，属性就丢了 →
**jump 静默失效**，而且只在真跑到上限时才暴露。

异步路径（`astream`）额外需要注意：`aafter_model` 不会自动转调同步实现，
必须自己写一份**并且**同样加装饰器。

【实测】`AGENT.get_graph().nodes` 中出现
`StepLimitMiddleware.before_model` / `TokenBudgetMiddleware.after_model` 且存在 `__end__`，
说明跳转能力已注册。

### 3.3 墙钟为什么不在中间件里

中间件能抛异常中断，但**发不了 SSE 事件** —— 超时后用户依然只看到"说到一半没了"。
放在 `chat.py` 才能在中断后继续 `yield truncated` 与 `done`。

`asyncio.timeout` 的取消会传播到 httpx 的在途请求，不会留下悬挂的模型调用。

### 3.4 三个实测截断

```
truncated{"reason":"max_model_calls"}   // MAX_MODEL_CALLS=1
truncated{"reason":"max_tokens"}        // MAX_TOTAL_TOKENS=1000
truncated{"reason":"wall_clock"}        // WALL_CLOCK_S=1
```

三条都伴随 `done{"partial":true}`，且历史条目带 `"partial": true`。

> 测试时用 1000 / 1 而不用 2000 / 3：单次调用约 1500 token、单次响应约 2 秒，
> 阈值卡在边界上可能不触发。**这不是放宽标准，是让测试可复现。**

---

## 4. 重复动作检测

### 做法

`wrap_tool_call` 里比对签名，连续 N 次相同 → **不执行工具**，直接返回一条
`ToolMessage`（"同一检索已连续执行 N 次…"），让模型用已有信息作答。

### 归一化三件事（缺一条就漏检）

| 规则 | 不做的后果 |
|---|---|
| `None` 与 `""` 视为"没传" | 模型一次传 `crop=""`、一次传 `None`，同一次检索被判成两个动作 |
| 字符串压空白 | `"番茄 黑点"` 与 `"番茄   黑点"` 被当成不同查询 |
| key 排序 | dict 插入顺序不同 → JSON 不同 → 签名不同 |

### 只认"连续"

`A → B → A → B` 是正常的探索策略，不是死循环。参数一变更就重置计数。
阈值取 3：偶发地重查一次是合理的"再确认"。

### 为什么计数放 RunContext

中间件实例是全局共享的。放 `self` 上，"上一次签名"会跨请求残留 ——
两个用户问同一个作物时，第二个用户第一次检索就被判成重复并短路。
而"同作物同症状"恰恰是高频正常情况。

【单测】覆盖：归一化等价、第 3 次短路、交替参数不误杀、`""`/`None` 等同。
【推断】真实链路不保证能复现（模型很少用完全相同参数连查三次）。

---

## 5. 跨轮上下文压缩

### 策略

```
首条原文（含图片 VL 描述） + 早期对话摘要 + 最近 6 条原文
```

- **首条永不压**：图片的 VL 描述只存在于首条，丢了模型就"失明"
- 只压 `[1, total - keep)`，游标 `upto` 保证幂等
- 摘要以 `system` 角色插入首条之后（用 user/assistant 会破坏轮次配对）
- 有摘要时返回 `n+1` 条 —— 摘要替代的是"被压掉的十几条"，不挤占窗口

### 为什么只压跨轮，不压单次运行内

一次诊断最多 8 次模型调用，消息量不大；而工具返回的文档原文**既是回答依据也是溯源依据**，
压掉等于丢证据。真正会膨胀的是跨轮历史。

### 为什么 `/diagnose` 不读摘要

`_valid_names` 要求"病名逐字出现在对话里"。摘要是模型改写过的转述，
拿它做抽取等于**拿二手转述当证据**。故 `include_summary=False`。

### 失败降级

| 失败 | 处理 |
|---|---|
| 读 Redis 失败 | 本次不压，直接返回 |
| 模型超时/报错 | 不写、不推游标，**旧摘要保留**（丢了等于让模型忘掉前文） |
| 结果空白 | 不写（见 6.2） |
| 写 Redis 失败 | 记 warning，下次重来 |

### 坑：压缩在"读历史之前"执行

所以第 N 轮请求开始时 list 长度是 `2(N-1)`。阈值 12 意味着**第 8 轮**才触发，
而不是第 7 轮。验收时算错这一轮，会误判成"功能没生效"。

【实测】同一 session 连发 8 轮后：`upto=8`、`LLEN=16`（原始不删）、
日志 `已压缩 7 条历史（14 -> 7，保留最近 6 条）`。

---

## 6. 两个值得单独记的坑

### 6.1 token 用量被放大 78 倍

**现象**：一个 12 字的问题报出 `prompt_tokens: 60256`、`completion_tokens: 3103`。

**因果链**：

```
provider 在每个流式 chunk 都带「累计」usage（不符合 OpenAI 规范）
  ＋  LangChain 合并 AIMessageChunk 时用 add_usage 相加（对规范流是正确行为）
  ＝  N 个 chunk 的累计值被加了 N 次
```

实测数据：`chunks=1632, with_usage=1632`，每块都带一份完整累计值；
`60256 / 772 ≈ 78`，正好对应那次请求的 chunk 数。

**修法**：在 `_astream` 里截住**最后一个 chunk** 的 usage，绕开合并路径
（`core/llm_usage.py`）。拿到的是 provider 原始真值。

**为什么不能自己数 token**：这是推理模型，`reasoning_tokens` 不经过输出流
（实测一句话 1522 输出 token，其中 693 是思考）。数可见文本会差 75 倍。

**代价**：依赖 `_astream` 这个私有方法，LangChain 升级要做回归，
所以单测里钉了"取最后一块、不是相加"。

### 6.2 空白摘要会永久吞掉历史

**现象**：模型返回 `"   "`（纯空白），代码判断"非空"→ 写入 Redis → **游标推进**。
那几条被标记为"已摘要"的历史从此再也读不到。

**修法**：`text = (text or "").strip()` 之后再判空；不写、不推游标。

**教训**：正常路径写错会立刻报错；**降级路径写错会静默损坏数据**。
这类分支的测试价值高于正常路径。

---

## 7. SSE 契约

```
token × N  →  sources（可选）  →  truncated（可选）  →  done
```

| 事件 | 字段 | 说明 |
|---|---|---|
| `truncated` | `reason` | `max_model_calls` / `max_tokens` / `wall_clock` / `error:XXX` |
| `done` | `content`、`partial` | `partial=true` 表示被截断 |

**后端只给 reason，不给中文文案** —— 文案属展示层，写死在服务端会把 i18n 焊死。

顺序固定：先 `truncated` 再 `done`，前端收到 `done` 时状态已完整。

---

## 8. 配置

| 变量 | 默认 | 含义 |
|---|---|---|
| `MAX_MODEL_CALLS` | 6 | 模型调用次数上限（≈ 最大步数） |
| `MAX_TOOL_CALLS` | 8 | 工具调用次数上限，超限不终止 |
| `MAX_TOTAL_TOKENS` | 20000 | 单请求累计 token（含 reasoning） |
| `WALL_CLOCK_S` | 90 | 整次请求的总时长 |
| `MAX_REPEAT_ACTIONS` | 3 | 连续相同动作判定阈值 |
| `SUMMARY_ENABLED` | 1 | 跨轮压缩开关 |
| `SUMMARY_TRIGGER_TURNS` | 12 | 超过多少条开始压缩 |
| `SUMMARY_KEEP_RECENT` | 6 | 保留最近多少条原文 |
| `SUMMARY_MAX_CHARS` | 600 | 摘要硬上限 |
| `TRACE_ENABLED` | 1 | trace 开关（关掉后队列与 writer 都不创建） |
| `TRACE_QUEUE_MAX` | 2000 | 队列上限，满了丢弃 |
| `TRACE_ARGS_PREVIEW` | 80 | 入参预览长度 |

---

## 9. 长期演进：为什么没上 checkpointer

考虑过用 `RedisSaver` 替代手写 Redis 历史，放弃的三条理由：

1. **依赖门槛**：`langgraph-checkpoint-redis` 未安装，且需要 RedisJSON + RediSearch 模块；
   现有的 `redis@sha256:...` 镜像要实测 `FT._LIST` 才能确认，否则得换 `redis-stack`。
2. **语义不匹配**：checkpointer 存的是整个 thread 的 state，不是"最近 6 条 + 首条常驻"。
   现有三条业务规则一条都省不掉，只是从"拼 messages"变成"读 state 后裁剪"。
3. **写放大**：每个 superstep 一个 checkpoint，含全部 ToolMessage 原文（一次检索 6 篇文档），
   体积比现在存纯文本大一到两个数量级。

**收益只有一条**（压缩结果自动持久化），不值得这次迁移。等真要做 human-in-the-loop
或断点续跑时再上，那时它带来的能力才配得上成本。

---

## 10. 已知限制

| 限制 | 说明 |
|---|---|
| 原始历史只增不减 | 压缩只影响读视图，`LLEN` 会持续增长；可回滚，但长会话占内存 |
| token 预算多花一次调用 | 在 `after_model` 检查，当次调用已经花掉 |
| 重复检测难复现 | 真实链路里模型很少用完全相同参数连查三次 |
| 单 worker | BM25 索引是进程内缓存，多 worker 会 N 倍内存（见 Dockerfile 注释） |

---

## 11. 面试口述（60 秒）

> 我给这个 Agent 加了四层加固：可观测、可熔断、防死循环、控上下文。
>
> 可观测是结构化的 trace，每步记工具名、耗时、token、错误类型。
> 熔断有三道：模型调用次数、token 预算、墙钟超时，任一超限就返回已生成的部分内容，
> 并通过 SSE 的 truncated 事件告诉前端"这是被截断的，不是答完了"。
>
> 做的过程中踩了两个坑。第一个是 token 数被放大 78 倍 —— 供应商在每个流式 chunk 都
> 带累计 usage，而 LangChain 合并 chunk 时会把它们相加。我改成在自己的 `_astream` 里
> 截最后一个 chunk，绕开合并。第二个是空白摘要会推进游标，导致历史被永久吞掉，
> 是测试抓出来的。
>
> 还有一个设计上的取舍：中间件能"停"但发不了 SSE，所以"停"和"说清楚为什么停"
> 必须拆到两个地方，中间只靠一个 stop_reason 传递。
