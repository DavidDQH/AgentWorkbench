# AgentWorkbench

**一个可以逐步调试的 Python 编程智能体。** 给它一个工作目录和一条任务，它可以读取源码、修改文件、运行测试，并在结束时汇总变更、工具调用和模型用量。

如果你关心的是模型接入之后的工程问题，可以从一个场景开始：**智能体刚写完文件，还没跑测试，用户就点了停止。** 文件改了吗？第二个工具还会执行吗？页面断线后，如何知道这次任务到底做到了哪一步？

[快速开始](#快速开始) · [运行架构](#运行架构) · [取消与恢复](#取消与恢复) · [Web 接口](#web-接口) · [模块索引](#模块索引) · [验证记录](#验证记录)

> AgentWorkbench 基于 [aitachi/miniagent](https://github.com/aitachi/miniagent) 整理，沿用 `miniagent` 包名、命令入口和 `MINIAGENT_*` 配置。这里提供运行示例、源码导读与可复现的离线验证。

## 快速开始

需要 Python 3.10+。运行时依赖只有 `requests`。以下命令在仓库根目录执行。

```bash
git clone https://github.com/DavidDQH/AgentWorkbench.git
cd AgentWorkbench
python -m venv .venv
```

Windows PowerShell 使用 `.\.venv\Scripts\Activate.ps1` 激活环境，macOS / Linux 使用 `source .venv/bin/activate`。Windows 若没有 `python` 命令，可先用 `py -3.12 -m venv .venv`。

### 第一次运行，先看一次可重复的取消

这组测试使用模拟模型，不需要 API Key。即使模型供应商不可用，也能单独验证执行循环。

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -p test_all.py -k test_cancel_mid_tool_batch_records_started_and_skips_rest -v
```

预期看到 `Ran 1 test` 和 `OK`。用例让模型一次返回两个工具调用，在第一个执行期间触发取消。检查点能拦住第二个调用，同时消息历史里依然有两条对应的工具结果。下文会解释为什么需要第二条。

### 接入模型，完成一次文件修改

通过环境变量注入 `MINIAGENT_API_KEY`。默认使用 DashScope 的 OpenAI 兼容接口。若切换供应商，请一并设置 `MINIAGENT_BASE_URL` 和 `MINIAGENT_MODEL`，选用支持工具调用的模型。在线调用会产生用量。

在新的测试目录里运行，避免让智能体接触日常项目中的密钥和未提交改动。

```bash
mkdir demo-workspace
python -m miniagent --workdir ./demo-workspace --permission ask --task "创建 slug.py 和 test_slug.py。实现 slugify，把 Hello World 转成 hello-world，补充空字符串和连续空格用例，再用 python -m unittest -v 验证。"
```

检查生成的两个文件、测试进程退出码和实际执行的用例。如果只看到模型回答“已经通过”，请在工作目录手动执行 `python -m unittest -v` 复核。

| 场景 | 命令 |
| --- | --- |
| 交互式修改，逐步确认操作 | `python -m miniagent --workdir ./demo-workspace --permission ask` |
| 恢复终端会话 | `python -m miniagent --workdir ./demo-workspace --resume <JSONL文件路径> --permission ask` |
| 接入支持 ACP 的宿主 | `python -m miniagent --acp` |
| 在 Docker 中试用 | `docker build -t agentworkbench .`，然后执行 `docker run --rm -it -e MINIAGENT_API_KEY agentworkbench --permission ask` |

上面的容器命令没有挂载宿主目录，退出后容器内的改动会被清除。若需保留结果，请将独立测试目录挂载到 `/workspace`。

## 运行架构

```mermaid
flowchart TD
    CLI["CLI · 交互 / 单次任务"] --> A
    ACP["ACP · stdio JSON-RPC"] --> A
    WEB["Web · HTTP"] --> DB[("SQLite · 会话 / 运行 / 事件")]
    WEB --> Q["调度器 · 会话互斥 / 用户配额 / 有界队列"]
    Q --> A["Agent._run_turn"]
    A --> C["检查取消、预算和上下文长度"]
    C --> L["模型调用 · 普通响应或 SSE"]
    L --> D{"有工具调用？"}
    D -->|有| T["校验参数、权限与路径，执行工具"]
    T --> R["按 tool_call_id 回填结果"]
    R --> A
    D -->|无| F["返回回答"]
    A -.-> S["JSONL · 对话与压缩快照"]
```

### 从一条任务看主循环

以刚才的 `slugify` 为例，下面是一条可能的执行路径。工具调用顺序由模型决定。

1. **读环境。** [CLI](miniagent/cli.py) 创建 Agent，传入工作目录、权限模式与会话记录。[上下文模块](miniagent/context.py) 在调用模型之前检查剩余空间。
2. **决定下一步。** [模型客户端](miniagent/llm.py) 返回文本或工具调用。流式响应中，函数名和参数可能分散在多个片段里，客户端先拼接，再交给执行循环。
3. **写文件。** [工具运行时](miniagent/tools.py) 根据注册信息处理参数，结合角色、路径限制和 Hook 判断是否允许执行。工具返回状态、错误信息或产物引用。
4. **读测试失败信息。** 如果连续空格用例失败，退出码和输出会随工具结果回到消息列表。模型据此修改实现，再次运行测试。
5. **结束与复核。** 模型不再请求工具时正常结束。步数或 Token 预算耗尽也会触发收尾。[变更报告](miniagent/changes.py) 让人可以对照文件差异与命令结果检查交付。

主循环在 [loop.py](miniagent/loop.py) 的 `Agent._run_turn`。阅读时可以只跟踪三个变量：消息列表 `self.messages`、取消信号 `cancel` 和当前步数 `steps`。

## 取消与恢复

### 点下停止时，文件到底改了没有？

假设同一轮返回两个调用，A 写入 `slug.py`，B 执行测试。此时 A 已开始，B 尚未开始。

| 时间点 | 运行时行为 | 用户能确定什么 |
| --- | --- | --- |
| 用户点停止 | Web 层向本次运行发出取消信号，进入 `cancelling` | 请求已收到，A 仍可能写入 |
| A 返回 | 保存 A 的实际结果，检查下一次工具调用前的取消信号 | 可以检查写入结果 |
| B 被跳过 | 为 B 填入带取消状态的工具结果 | 没有执行测试，不能宣称验证通过 |
| 本轮结束 | 记录取消状态，保留会话历史 | 可以检查文件，再决定续聊还是撤销改动 |

为什么 B 也要有返回值？模型之前已经发出了两个 `tool_call_id`。只保存 A 的结果会留下一个悬空调用，恢复时下一次模型请求可能因消息序列不完整而失败。

**取消的边界**：关闭客户端响应流无法证明供应商已停止推理。已经开始的命令可能继续执行，已经落盘的文件也不会自动复原。要判断远端计费是否停止，需要查看供应商侧的请求和用量记录。

### 超时重试、继续对话和查询进度，分别用哪个 ID？

| 标识 | 生命周期 | 使用方法 |
| --- | --- | --- |
| `request_id` | 一次业务提交 | 网络超时后原样重试，复用相同的值。用户改变任务内容后换新值 |
| `run_id` | 一次运行 | 查询状态、拉取增量、补充指导或取消。页面切换任务后忽略旧 ID 的迟到响应 |
| `session_id` | 多轮对话 | 上一轮结束后传回此值，沿用工作目录和对话记录 |

[存储层](miniagent/store.py) 在同一条 SQL 写入语句中判断用户和请求键是否已存在。重复命中时返回已有的 `run_id` 和 `duplicate: true`。去重范围是**同一用户**，跨会话复用同一个键也可能命中旧任务。请求键最多保留 64 个字符，省略时不启用这项去重。

### 服务重启后怎么继续？

- **先查运行记录。** Web 启动时将遗留的活动任务标为 `interrupted`。重启恢复的是运行记录，进程中断时正在执行的命令不会从断点继续。
- **再查写入。** 对结果未知的写操作，检查目标文件、差异和外部系统状态。确认已生效，或人工撤销后，再登记 `confirmed` 或 `rolled_back`。登记状态本身不会执行回滚。
- **最后续聊。** 终端用 `--resume` 重放 JSONL，Web 使用原 `session_id` 和新的 `request_id` 发起下一轮。若前一轮已经成功写入，只补跑测试即可。

## Web 接口

**先限制访问范围。** [Web 服务](miniagent/web.py) 默认监听 `0.0.0.0:19120`。未配置用户表时，请求使用本地管理员身份。请在隔离环境中运行，限制入站连接，并在启动前设置 `MINIAGENT_WEB_USERS`。浏览器使用 localhost 访问并不会改变服务监听范围。

用户表格式为 `用户名:令牌:角色`，多个用户用分号分隔。首次试用建议使用 `viewer` 只读角色。下面假设已通过环境变量 `AGENT_DEMO_TOKEN` 提供随机令牌，并已配置模型密钥。

```powershell
$env:MINIAGENT_WEB_USERS = "demo:$($env:AGENT_DEMO_TOKEN):viewer"
python -m miniagent.web
```

打开 [本地页面](http://127.0.0.1:19120) 输入用户名和令牌，或在另一个已设置同一令牌的 PowerShell 窗口中试验超时重试。此示例会提交真实模型请求。

```powershell
$base = 'http://127.0.0.1:19120/api'
$headers = @{ 'X-User' = 'demo'; 'X-Token' = $env:AGENT_DEMO_TOKEN }
$body = @{ text = 'Explain what a unit test is.'; request_id = [guid]::NewGuid().ToString() } | ConvertTo-Json
$params = @{ Uri = "$base/run"; Method = 'Post'; Headers = $headers; ContentType = 'application/json'; Body = $body }
$first = Invoke-RestMethod @params
$retry = Invoke-RestMethod @params
$retry.duplicate -and ($retry.run_id -eq $first.run_id)
Invoke-RestMethod "$base/run/$($first.run_id)" -Headers $headers
```

预期比较结果为 `True`。这只验证了重复提交命中了同一次运行，模型是否成功回答还要看最后一条命令返回的状态。

| 请求 | 用途 |
| --- | --- |
| `POST /api/run` | 提交 `text`，可选 `session_id`、`request_id`。也可通过 `Idempotency-Key` 请求头提供请求键 |
| `GET /api/run/<id>` | 查看任务状态、输出、用量和变更报告 |
| `GET /api/run/<id>/tail?from=0` | 拼接返回的 `deltas`，下次用返回的 `n` 作为游标 |
| `GET /api/run/<id>/events` | 回看排队、启动、指导和结束等事件 |
| `POST /api/steer/<id>` | 通过 `{"text":"先不要改文件"}` 补充指导，在后续检查点消费。通道关闭后需另开一轮 |
| `POST /api/cancel/<id>` | 请求停止，随后查询运行状态直到结束 |
| `GET /api/sessions` | 列出当前用户的会话，选择要继续的会话 |
| `GET /api/queue`、`GET /api/audit` | 管理员查看队列和审计记录 |
| `GET /api/writes`、`POST /api/writes/<id>` | 管理员查询并登记核对结果，这里的 ID 是写记录 ID |

模型到服务端可以使用 SSE。浏览器到服务端使用带游标的 HTTP 轮询。断线后可以通过事件接口确认任务进度，事件记录不包含完整的逐字响应。

### 并发与限流

| 资源 | 默认限制 | 超限时如何处理 |
| --- | --- | --- |
| 单个会话 | 同时执行一轮 | `409 per_session`，等待上一轮结束，或用 steer 补充要求 |
| 单个用户 | 2 个活跃任务，含排队 | `429 per_user`，先查询已有任务 |
| 全局任务 | 2 个 Worker，队列容量 50 | `503 queue_full`，客户端退避，确认原请求状态后再提交 |
| 单个任务 | 最多 3 个并行子任务 | 限制并行调查数量，避免单个任务占用全部资源 |
| 模型调用 | 默认关闭 RPM 限制 | 配置后普通调用与流式调用共享滑动窗口 |

调度器在进程内协调执行。SQLite 多连接下的请求去重测试，不能证明多个服务实例共享同一套并发限制。

## 模块索引

按排查问题的顺序读源码。先找触发条件，再看状态存在哪里，最后找对应测试。

| 要解决的问题 | 源码入口 | 关键机制 |
| --- | --- | --- |
| 一轮任务何时结束 | [loop](miniagent/loop.py) · [runstate](miniagent/runstate.py) | 步数预算、取消检查点、运行中追加指导 |
| 流式工具参数不完整 | [llm](miniagent/llm.py) · [results](miniagent/results.py) | 分片拼接、错误分类、可重试标记与产物引用 |
| 工具能否访问目标文件 | [tools](miniagent/tools.py) · [sandbox](miniagent/sandbox.py) · [identity](miniagent/identity.py) | 工具注册、参数校验、路径检查、角色策略与审计 |
| 长会话如何保留上下文 | [context](miniagent/context.py) · [session](miniagent/session.py) | 达到阈值后压缩中段，保留头尾，重放压缩快照 |
| 如何继续未完成的计划 | [plan](miniagent/plan.py) · [memory](miniagent/memory.py) | 计划检查点、记忆快照、追加记录来源 |
| 多人同时提交会怎样 | [concurrency](miniagent/concurrency.py) · [store](miniagent/store.py) | 队列准入、用户配额、会话版本、运行事件与写入核对 |
| 如何并行调查多个文件 | [subagent](miniagent/subagent.py) | 独立消息列表、只读调查、共享工作目录 |
| 如何核算代价和交付 | [telemetry](miniagent/telemetry.py) · [changes](miniagent/changes.py) | 主任务、子任务和压缩用量归集，结合文件差异与命令退出码复核 |
| 怎样扩展能力 | [skills](miniagent/skills.py) · [hooks](miniagent/hooks.py) · [mcp](miniagent/mcp.py) | 按需加载技能、进程外拦截、通过 stdio 注册只读 MCP 工具 |
| 宿主怎样接入 | [cli](miniagent/cli.py) · [web](miniagent/web.py) · [acp](miniagent/acp.py) | 终端交互、HTTP 任务接口、标准输入输出上的 JSON-RPC |

### 扩展示例

- **增加工作流程**：参考 [skills](skills/) 中的 `SKILL.md`。适合把“先复现失败，再修复并回归”这样的步骤写成可复用说明。
- **在工具调用前检查策略**：参考 [hooks.d](hooks.d/) 的示例。先在独立目录验证允许、拒绝与超时三条路径。
- **连接外部工具**：查看 [MCP 桥接实现](miniagent/mcp.py) 和 [TestMCPBridge](tests/test_all.py)。接入前检查服务来源及实际权限，只读标记不能约束外部进程的全部行为。

## 常用配置

下表中的名称统一添加 `MINIAGENT_` 前缀，例如 `MODEL` 对应 `MINIAGENT_MODEL`。

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `API_KEY` | 未设置 | 在线模型密钥，运行时注入 |
| `BASE_URL` | `https://dashscope.aliyuncs.com/compatible-mode/v1` | OpenAI 兼容接口地址 |
| `MODEL` | `qwen3.7-max` | 代码默认值，实际可用性取决于账号与服务商 |
| `WORKDIR` / `PERMISSION` | 当前目录 / `auto` | CLI 工作目录与权限模式，初次运行建议显式指定 `--permission ask` |
| `MAX_CONTEXT` | 300000 | 上下文预算，达到约 85% 时触发压缩，请按模型窗口调整 |
| `MAX_STEPS` / `SUBAGENT_MAX_STEPS` | 60 / 30 | 主任务和子任务的步数限制 |
| `TASK_TOKEN_BUDGET` / `RPM_LIMIT` | 0 / 0 | 任务 Token 预算与每分钟请求限制，0 表示关闭对应限制 |
| `WORKERS` / `USER_MAX_RUNS` / `QUEUE_MAXLEN` | 2 / 2 / 50 | 全局执行数、用户活跃数、队列容量 |
| `SUBAGENT_CONCURRENCY` | 3 | 每个任务的子任务并行上限 |
| `WEB_PORT` / `WEB_ROOT` | 19120 / 系统临时目录下的 `miniagent_web` | Web 端口、工作目录和 `state.db` 所在位置。需要跨重启保留数据时使用持久目录 |
| `WEB_USERS` | 空 | 用户和角色列表，留空时按本地管理员处理 |

## 验证记录

在 Windows、Python 3.12 环境下运行以下两条命令，**共 13 项通过**。快速开始中的单条取消用例已包含在内。

```bash
python -m unittest discover -s tests -p test_store_admission.py -v
python -m unittest discover -s tests -p test_all.py -k TestTaskScheduler -k TestLoopCancellation -k TestCompactionReplay -k TestStreaming -v
```

| 测试组 | 数量 | 检查内容 |
| --- | ---: | --- |
| [AdmissionTests](tests/test_store_admission.py) | 2 | 8 个数据库连接并发提交相同请求、时间戳相同的记录排序 |
| [TestTaskScheduler](tests/test_all.py) | 3 | 会话互斥、用户限制、跨会话并行、满队列拒绝 |
| [TestLoopCancellation](tests/test_all.py) | 4 | 不同取消时机及只读用户写入限制 |
| [TestCompactionReplay](tests/test_all.py) | 1 | 压缩后恢复的消息与原记录一致 |
| [TestStreaming](tests/test_all.py) | 3 | 参数拼接、残缺参数和流中取消 |

这些用例没有调用真实模型，未覆盖在线吞吐量、供应商计费停止时间或多实例调度。工具路径检查和角色权限也无法取代操作系统级隔离，运行不受信任的代码时应使用独立容器或虚拟机。

## 延伸阅读与来源

- [源码导读](.github/runtime-guide.md) · [设计决策](DESIGN.md) · [原版长文与历史压测记录](https://github.com/DavidDQH/AgentWorkbench/blob/dc3643f1e4db508cea1930d0cf841d333fcbdc2f/README.md)
- [完整技术报告 PDF](docs/miniagent_report_full.pdf) · [工程问答 PDF](docs/miniagent_interview.pdf) · [报告源文件](report/)

设计与决策详情见 [`DESIGN.md`](DESIGN.md)，完整论证见[技术报告 PDF](https://github.com/aitachi/miniagent/blob/main/docs/miniagent_report_full.pdf)。

素材来源：《Agent 模块化设计教程 v2》· kimi-code v0.34 · hermes-agent 0.18.0。
