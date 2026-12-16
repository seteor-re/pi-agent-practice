# 实践 02 · 组织建仓与源码分析

| 项目 | 记录 |
| --- | --- |
| GitHub | `seteor-re` |
| 小组 | 第 26 组 · WeLikeVibeCoding |
| 小组仓库 | [WeLikeVibeCoding/pi-hunnu-2026](https://github.com/WeLikeVibeCoding/pi-hunnu-2026) |
| 实际 clone 地址 | `https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git` |
| 分支和版本 | `main` · [`add7e057e3f3ffc856ac9e4a5841d82fe6081745`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/add7e057e3f3ffc856ac9e4a5841d82fe6081745) |

先核对仓库属于小组组织、源仓库是课程组织，再从小组 fork 做了 `main` 分支的浅克隆。终端截图显示本地检出目录、`origin`、分支、完整哈希及 `packages/`。本报告以该哈希为基准读源码。重点追踪的是 `coding-agent`、`agent`、`ai` 和 `schema`。

![组织仓库页面](evidence/team-repository.png)

![S1 本地源码和 Git 版本核对](evidence/source-checkout.png)

## 构建顺序

`telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`

顺序来自[固定版本的根 package.json](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/add7e057e3f3ffc856ac9e4a5841d82fe6081745/package.json) 中的 `scripts.build`。箭头在这里表示执行先后，后面的模块图用箭头表示声明的直接依赖。

## 模块分析

表中 `tsc` 指包目录中的 `tsc -p tsconfig.build.json`，向该包的 `dist/` 生成 JavaScript 和类型声明。直接依赖列核对 11 个模块之间的 `dependencies`，其中 `chord` 的实际包名是 `@earendil-works/chord`，`agent` 是 `@earendil-works/pi-agent-core`。在 11 个包的开发、可选及 peer 依赖中，没有发现需要额外画入图中的相互依赖。

| 目录 | 实际职责 | 本包的构建及产物 | 直接依赖 | 源码依据 |
| --- | --- | --- | --- | --- |
| `telemetry` | 统一记录事件、span 和属性，给采集方提供公共约定 | `tsc`，输出公共接口、渲染和测试入口 | 无 | `src/index.ts`、`src/render.ts`、`package.json` |
| `schema` | 编译 JSON Schema 并校验值，提供常用格式检查 | `tsc`，输出校验及格式入口 | 无 | `src/index.ts`、`src/formats/index.ts`、`package.json` |
| `chord` | 组织跨进程的对象，提供文档、变更和同步运行时 | `tsc`，输出核心、同步及 Node 等子入口 | `schema`、`telemetry` | `src/index.ts`、`src/sync/index.ts`、`package.json` |
| `tui` | 处理终端输入、组件和差分渲染 | `tsc`，输出终端运行时和组件 | 无 | `src/index.ts`、`src/tui.ts`、`package.json` |
| `codemode` | 把注入的工具作为受限 JavaScript 执行时的能力 | `tsc`，输出执行入口、声明生成及 Worker 入口 | 无 | `src/index.ts`、`src/declarations.ts`、`src/runtime/worker.ts`、`package.json` |
| `mcp` | 实现 MCP 客户端和认证相关能力，供上层接入 MCP 服务器 | `tsc`，输出客户端、OAuth 和测试入口 | 无 | `src/index.ts`、`src/oauth/index.ts`、`package.json` |
| `ai` | 维护模型目录，适配不同模型 API，归一化消息和流式事件 | 先生成模型目录，再校验模型数据、执行 `tsc`、复制 provider JSON 到 `dist/` | `schema`、`telemetry` | `catalog/generate.ts`、`src/index.ts`、`package.json` |
| `durable` | 组织可持续的会话、任务、工具和存储 | `tsc`，输出会话运行时、工具及存储等入口 | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `src/index.ts`、`src/storage/jsonl/index.ts`、`package.json` |
| `env` | 提供远程执行环境客户端以及经 SSH 部署的运行组件 | `tsc`，输出远程环境客户端和实现 | `chord`、`durable` | `src/index.ts`、`package.json` |
| `agent` | 承载消息状态和 Agent 循环，在模型调用之间调度工具 | `tsc`，输出 Agent、循环和类型 | `ai`、`schema` | `src/agent.ts`、`src/agent-loop.ts`、`package.json` |
| `coding-agent` | 把 Agent 和模型能力接到 CLI、交互界面、会话及工具上 | 先编译未打包的入口并复制资源，再构建 `dist/bundle` | `agent`、`ai`、`codemode`、`mcp`、`tui` | `src/cli.ts`、`src/modes/interactive/interactive-mode.ts`、`package.json` |

## 模块层级与依赖关系

从上到下分为入口、编排、服务和基础契约。以职责分层，所以同层对象也可能依赖彼此，例如 `env → durable`。图中箭头沿使用方向，每条边都对应一个包的 `dependencies` 声明。[可编辑 Mermaid 源码](module-dependencies.mmd)

```mermaid
flowchart TB
  subgraph interface[交互入口]
    CLI[coding-agent]
  end
  subgraph orchestration[运行与编排]
    AG[agent]
    EN[env]
    DU[durable]
  end
  subgraph services[模型接入、对象运行时和界面服务]
    AI[ai]
    CH[chord]
    TU[tui]
    MC[mcp]
    CO[codemode]
  end
  subgraph foundation[基础契约]
    SC[schema]
    TE[telemetry]
  end
  CLI --> AG & AI & CO & MC & TU
  AG --> AI & SC
  EN --> CH & DU
  DU --> CH & AI & CO & SC & TE
  AI --> SC & TE
  CH --> SC & TE
```

## 三个问题

1. **两个层级的 `npm run build` 分别读什么配置？** 根命令读取根 `package.json` 的 `scripts.build`，用 `cd` 和 `&&` 依次进入各包，前一条命令退出码为零才执行下一条。包内命令读取包自己的 `package.json`。常规包调用 `tsc` 读取相应 `tsconfig.build.json`，`ai` 与 `coding-agent` 还分别执行目录数据生成或资源复制及打包步骤。
2. **构建顺序和依赖有何关系？** 依赖包在消费方之前构建，供导出的 `dist` 入口及声明文件使用。脚本还为彼此独立的包指定顺序。比如 `tui` 后面是 `codemode`，两者的 `package.json` 都没有声明对方。
3. **一条多模块路径如何分工？** `coding-agent → agent → ai → schema`。`coding-agent` 收集 CLI 输入，并把当前会话和工具交给 `agent`。`agent` 驱动模型请求、执行返回的工具调用并整理工具结果。`ai` 负责与模型适配器交换流式数据，也使用 `schema` 校验结构化参数。这个路径可以解释为何更换模型服务时仍可沿用相同的会话和工具协议。
