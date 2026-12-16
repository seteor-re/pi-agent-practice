# 实践 04 · Pi Agent 模型调用与运行流程

使用第 26 组的 [Pi 仓库](https://github.com/WeLikeVibeCoding/pi-hunnu-2026)，基准版本为 `add7e057e3f3ffc856ac9e4a5841d82fe6081745`，模型为本地 Qwen 3.5 4B。两场实验用同一个编译产物、同一个模型和同一工具列表，各自从空会话开始。证据图的日志来自实际运行中的标准错误输出，工具事件和模型回复来自 Pi 的 JSON 输出。

## 修改、编译和启动

- 在 `packages/agent/src/agent-loop.ts` 的 `await streamFunction(...)` 上方加入 `console.error("[P4] Agent 即将请求模型")`。每次进入模型请求时记录一条。
- 在同一文件的工具结果 `for` 循环中，紧接 `currentContext.messages.push(result)` 加入 `console.error("[P4] 工具结果已加入上下文")`。每写入一条工具结果时记录一次。

[两处改动的补丁](practice-04.patch)随个人报告保存。利用实践 03 已生成并校验的模型数据运行 `npm run build:offline`，完整构建退出码为 0。用 `node .\packages\coding-agent\dist\cli.js` 启动 Pi 1.5.2。

![S1–S2 两处实际代码差异](evidence/source-diff.png)

![S3 重新编译和退出码](evidence/rebuild.png)

![S4 启动编译后的 Pi](evidence/built-cli.png)

## 会话 A · 直接问答

输入 `请直接用一句话解释什么是 Git 分支。`。工具事件为 0，标准错误只有一条 `[P4] Agent 即将请求模型`，因此这轮会话请求模型 1 次。最后回答是「Git 分支是工作区内的可移动指针，用于指向特定 commit。」这里按原样记录回复。Git 分支更准确地说是指向提交的可移动引用。

![S5 直接问答](evidence/p4-direct.png)

## 会话 B · 读取文件

在工作目录中写入 `practice4.txt`，其中一行为 `实验代号：cedar-482`。输入 `请用 read 工具读取当前目录的 practice4.txt，并原样告诉我文件中的实验代号。`。实际发生 1 次 `read` 调用，返回文件内容，最终回复「文件中的实验代号为：cedar-482」。日志按以下顺序出现。

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

![S6 读取文件、日志和最终回答](evidence/p4-read.png)

## 流程对照

会话 B 共请求模型 2 次。第一次的模型回复请求调用 `read`。本机 Pi 的 `read` 工具访问文件，Agent 把工具结果消息推进上下文。第二次模型请求同时携带上一条助手工具调用和本轮新加入的 `toolResult`。模型根据结果里的 `cedar-482` 组织回复。

```mermaid
flowchart LR
    U[输入提示词] --> C[coding-agent CLI]
    C --> G[agent 循环]
    G --> A[pi-ai API 适配器]
    A --> M[模型服务：本机 llama.cpp]
    M --> A
    A --> G
    G -- 会话 B 的工具调用 --> R[Pi read 工具]
    R -- 文件实际内容 --> G
    G -- 最终回复 --> C
```
