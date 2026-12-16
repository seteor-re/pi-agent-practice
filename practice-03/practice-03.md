# 实践 03 · Pi Agent 源码安装与编译

实验在 Windows PowerShell 执行。使用第 26 组的 [Pi 仓库](https://github.com/WeLikeVibeCoding/pi-hunnu-2026)，固定提交 [`add7e057e3f3ffc856ac9e4a5841d82fe6081745`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/commit/add7e057e3f3ffc856ac9e4a5841d82fe6081745)。源码目录是 `team`。下载记录见[实践 02](../practice-02/practice-02.md)。

## 检查环境和安装依赖

本机的 Node.js 为 `v24.11.1`，npm 为 `11.6.2`，Git 为 `2.48.1.windows.1`。根 `package.json` 要求 `node >=22.19.0`。进到仓库根目录再执行 `npm install --ignore-scripts --no-audit --no-fund`，让 npm 按根项目和工作区解析依赖。安装得到 335 个包，退出码为 0。`--ignore-scripts` 依照该仓库的依赖安装约定跳过生命周期脚本，教程要求的构建随后显式执行。

![S1 Node.js、npm 与 Git 版本](evidence/environment.png)

![S2 小组仓库检出记录](../practice-02/evidence/source-checkout.png)

![S3–S4 依赖安装及退出码](evidence/install.png)

## 编译并确认运行的版本

`npm run build` 按根 `scripts.build` 的顺序编译 11 个包。`ai` 更新模型目录并校验生成的模型数据。`coding-agent` 首先编译未打包的入口，再复制资源并生成可运行的 bundle。根构建退出码为 0，最终的 `packages/coding-agent/dist/bundle` 包含 84 个文件，显示大小约 9.4 MiB。

`Test-Path .\packages\coding-agent\dist\bundle\cli.js` 返回 `True`。`node .\packages\coding-agent\dist\bundle\cli.js --version` 和 `.\pi-test.bat --version` 都返回 `1.5.2`。其中 `.\pi-test.bat` 调用仓库内的 `pi-test.ps1` 并从 `packages/coding-agent/src/cli.ts` 启动，适合检查源码修改。`dist/bundle/cli.js` 加载编译并打包后的产物，适合验证交付版本。实验使用这两个显式路径核对版本，已安装的独立 Pi 客户端是 `1.10.0`。

![S5a 根构建结束和退出码](evidence/build.png)

![S5b 编译产物存在以及两个入口的版本](evidence/entrypoints.png)

## 源码版会话

运行仓库自己的 `.\pi-test.bat`，选择通过本机 llama.cpp 提供的 Qwen 3.5 4B。输入 `Explain the difference between source code and a compiled artifact in one sentence.`，模型返回了对源码和编译产物的区分。源码入口、提示词和回复记录如下。

![S6 源码版启动与回答](evidence/source-conversation.png)

## 遇到的问题和处理

- 终端直接连接 GitHub 时浅克隆长期没有完成。改用 Windows 已配置的网络代理，对小组仓库执行 `git clone --depth 1 --branch main`，随后用 `git remote -v`、`git branch --show-current` 和 `git rev-parse HEAD` 核对来源和版本。源码仍从小组仓库下载。
- 安装和构建时，npm 11.6.2 提示忽略项目 `.npmrc` 中不识别的 `min-release-age` 和 `min-release-age-exclude`。保留小组仓库配置，检查安装和构建的退出码，并通过实际执行两个入口确认结果。S4 保存了安装时的提示和退出状态。
- 本机未配置云模型账号。将 Pi 的 OpenAI 兼容 API 指向本机模型服务，鉴权值通过环境变量读取。启动 CLI 和调用模型是两个检查步骤，所以分别核对版本输出和实际回复。
