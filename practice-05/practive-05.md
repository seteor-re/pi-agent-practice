# 实践 05 · Pi Agent 工具调用与会话恢复

环境为 Windows，使用小组仓库 `add7e057e3f3ffc856ac9e4a5841d82fe6081745` 的 Pi 1.5.2，沿用[实践 04 的两行日志](../practice-04/practice-04.md)。三次对话使用同一本地 Qwen 3.5 4B，恢复和新建实验使用同一工作目录。

## A. 读取交接单

在工作目录放入 `handoff.txt`，内容如下。实验提示词只提出用 `read` 读取交接单，未包含实际启动命令。

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile cedar-731
```

实际调用了 1 次 `read`，参数是 `{"path":"handoff.txt"}`。按日志顺序，第一次请求模型，随后工具结果入上下文，第二次请求模型。最后回复给出了待办和完整的 `npm run demo -- --profile cedar-731`。

![A 真实文件读取与调用日志](evidence/p5-read.png)

### 图 1 · 一轮工具调用的代码级时序

```mermaid
sequenceDiagram
    actor U as 用户
    participant I as InteractiveMode / AgentSession
    participant A as Agent / agentLoop
    participant M as pi-ai 模型请求层
    participant R as read 工具
    U->>I: 提交读取 handoff.txt 的提示词
    I->>I: defaultEditor.onSubmit → session.prompt(text)
    I->>A: Agent.prompt()
    A->>M: streamFunction(model, llmContext)
    M->>M: 适配器 POST /v1/chat/completions 到 llama.cpp
    M-->>A: 模型返回含 path 参数的 read 工具调用
    A->>R: executeToolCalls 调用 read
    R->>R: createReadStream → selectLinesFromStream → 本机文件
    R-->>A: 含待办和完整命令的 ToolResultMessage
    A->>A: currentContext.messages.push(result)
    A->>M: 再次调用 streamFunction，带上 assistant 工具请求和 toolResult
    M->>M: 适配器向本机 llama.cpp 发出第二次模型请求
    M-->>A: 返回流式文本
    A-->>I: message_update → 更新 assistant 内容
    I-->>U: 显示命令和待办
```

- 界面提交和显示在 `packages/coding-agent/src/modes/interactive/interactive-mode.ts` 的 `defaultEditor.onSubmit`、`this.session.prompt(text)` 和 `message_update` 分支。`Agent.prompt()` 定义在 `packages/agent/src/agent.ts`。A 的记录使用同一个 CLI 的 JSON 输出模式，图中的界面链路对应交互模式入口。
- `packages/agent/src/agent-loop.ts` 的 `executeToolCalls` 调度工具。它把结果写回 `currentContext.messages`，并重新生成 `llmContext`。`packages/ai/src/api/openai-completions.ts` 用 `client.chat.completions.create(...)` 向模型服务发起请求。此实验的服务在本机的另一个进程运行。
- `packages/coding-agent/src/core/tools/read.ts` 中，普通文本、无 `offset`、无 `limit` 的输入满足 `isStreamableRange`，默认 `createReadStream` 通过 `readLocalFileChunks` 读取。本轮 `read` 参数和返回内容见截图。

## B. 恢复旧会话与新建会话

保持工作目录和模型一致。A 完成后退出进程，以 `-c` 启动并继续原会话，然后用 `/new` 新建会话。两个分支给出相同的英文提示词，要求根据现有对话写出完整启动命令、禁止工具调用，并在缺少命令时说 `COMMAND MISSING`。

| 会话 | 观察到的回复 | 本轮调用工具 |
| --- | --- | --- |
| `-c` 恢复 | `npm run demo -- --profile cedar-731` | 否 |
| `/new` 新会话 | `COMMAND MISSING` | 否 |

![B1 重新启动后看到原对话](evidence/p5-history.png)

![B2 -c 恢复后提交相同提示](evidence/p5-continue.png)

![B3 /new 后提交相同提示](evidence/p5-new.png)

### 图 2 · 模型所收到的消息

```mermaid
flowchart TD
    A[A 阶段已读 handoff.txt 并返回命令]
    A --> B[退出后带 -c 启动]
    A --> C[在相同工作目录输入 /new]
    B --> D[SessionManager.continueRecent 打开当前目录最近的 JSONL]
    C --> E[创建新的会话，历史消息列表从空开始]
    D --> F[buildSessionContext 恢复选定分支的历史]
    E --> G[输入同一个 README 提示]
    F --> H[输入同一个 README 提示]
    H --> I[模型收到历史里的 read 结果、旧回答和本轮提问]
    G --> J[模型收到新会话的本轮提问]
    I --> K[历史中可取回 cedar-731]
    J --> L[当前消息中没有 cedar-731]
```

`packages/coding-agent/src/main.ts` 在 `parsed.continue` 为真时调用 `SessionManager.continueRecent`。`packages/coding-agent/src/core/session-manager.ts` 的 `appendMessage` 保存消息，`buildSessionContext` 从活动分支生成可用的消息序列，`packages/coding-agent/src/core/sdk.ts` 在初始化时装入该序列。`/new` 从新的会话开始，即使两个会话共享同一个工作目录，模型也只能利用本次发送给它的上下文。
