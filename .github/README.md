# AgentWorkbench

用一个 Python 编程智能体研究三个工程问题：一次任务如何推进、用户叫停时哪些动作仍会执行、服务重启后怎样恢复现场。

本仓库 Fork 自 [aitachi/miniagent](https://github.com/aitachi/miniagent)，研读基线为 [f263014](https://github.com/aitachi/miniagent/tree/f263014e8379e55d44f5414bf716b180e5da9264)。AgentWorkbench 是这份学习分支的名字。原实现、测试和报告保留上游署名，Python 包名仍为 `miniagent`。本分支新增这份分层导读与验证记录。

[上游项目说明及运行方式](../README.md) · [设计文档](../DESIGN.md) · [测试目录](../tests/)

## 从一次请求读懂四层代码

| 层次 | 先看哪里 | 要回答的问题 |
| --- | --- | --- |
| 接口与调度 | [web.py](../miniagent/web.py) → [concurrency.py](../miniagent/concurrency.py) | 请求如何获得运行 ID？同一会话已有任务时，谁决定拒绝新请求？ |
| 执行循环 | [loop.py](../miniagent/loop.py) → [llm.py](../miniagent/llm.py) → [tools.py](../miniagent/tools.py) | 模型提出工具调用后，执行结果如何变成下一轮输入？ |
| 上下文与扩展 | [context.py](../miniagent/context.py) · [subagent.py](../miniagent/subagent.py) · [hooks.py](../miniagent/hooks.py) | 压缩时保留什么？子任务有哪些独立状态？工具执行前如何拦截？ |
| 持久化与恢复 | [store.py](../miniagent/store.py) · [session.py](../miniagent/session.py) · [runstate.py](../miniagent/runstate.py) | 重复请求怎样去重？中途停止的工具如何配对？哪些写操作需要人工核对？ |

## 重点案例：用户在工具执行中按下停止

假设模型一次提出两次工具调用。第一项已经开始写文件，第二项还在等待。

1. Web 层按运行 ID 请求取消，任务先进入 `cancelling`。此时不能向用户承诺写入已经停止。
2. 主循环在检查点读取取消标记。已经执行的工具保留结果，尚未执行的调用补上取消结果，使调用与返回保持配对。
3. 恢复前检查写操作记录。对于结果未知的操作，先核对文件实际状态，再决定是否重试。请求幂等不等于外部副作用自动回滚。

**自己验证**：从 [TestLoopCancellation](../tests/test_all.py) 的 `test_cancel_mid_tool_batch_records_started_and_skips_rest` 开始，对照 [Agent._run_turn](../miniagent/loop.py) 阅读。再看流式参数只收到一半的情况，确认残缺参数不会触发工具执行。

## 离线验证

在仓库根目录、独立 Python 环境下运行以下命令。用例使用本地测试数据与模拟模型，无需 API Key。

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -p test_store_admission.py -v
python -m unittest discover -s tests -p test_all.py -k TestTaskScheduler -k TestLoopCancellation -k TestCompactionReplay -k TestStreaming -v
```

本分支基线在 Windows、Python 3.12 下选测 **13 项，全部通过**。

| 测试组 | 数量 | 核对内容 |
| --- | ---: | --- |
| AdmissionTests | 2 | 八个连接同时提交相同请求、时间戳相同时的先后顺序 |
| TestTaskScheduler | 3 | 每会话及每用户限制、跨会话并行、队列满时拒绝 |
| TestLoopCancellation | 4 | 三种取消时机及只读用户写入限制 |
| TestCompactionReplay | 1 | 压缩后恢复的上下文与原记录一致 |
| TestStreaming | 3 | 流式参数拼接、残缺参数和中途取消 |

## 这些测试尚未回答的问题

- 客户端不再消费响应后，模型供应商是否真的停止推理？需要供应商侧的请求状态和用量记录验证。
- 多实例部署时，同一会话是否仍然串行？当前验证只覆盖单机调度和 SQLite 多连接。
- 子智能体拥有独立的消息列表，但共享工作目录。路径检查也不能替代操作系统级隔离。运行工具时请使用独立、可丢弃的测试目录。
