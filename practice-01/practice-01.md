# 实践 01 · Pi Agent 安装与使用

实验在 Windows PowerShell 执行。Pi 从 npm 安装到独立的实验目录，客户端版本为 `1.10.0`。本机模型服务使用 llama.cpp 的 OpenAI 兼容接口。实验配置通过环境变量读取该本地端点的 API key。

## 1. 安装并启动

```powershell
npm install --prefix .\client @earendil-works/pi-coding-agent@1.10.0
.\client\node_modules\.bin\pi.cmd --version
```

版本命令返回 `1.10.0`。然后进入专用实验目录启动 Pi，初次启动的界面显示版本、工作目录，并提示还没有模型配置。

![S1 Pi 客户端实际启动](evidence/pi-start.png)

## 2. 配置模型并完成一次会话

在 Pi 的 `models.json` 中注册本机模型提供方，`api` 设为 `openai-completions`，`baseUrl` 指向 `127.0.0.1` 上的 llama.cpp 服务，`apiKey` 从本地进程环境读取。注册 Qwen 3.5 4B（文本和图像），另一个本地端点提供 Qwen 3.5 2B（本次以文本配置）。配置方法见 [Pi 模型文档](https://docs.pi.dev/latest/models#configure-a-compatible-endpoint)。实验提示为 `Reply with one word: READY.`，Pi 返回 `READY`。

![S2 从 Qwen 3.5 4B 获取实际回答](evidence/first-reply.png)

## 3. 切换模型及思考级别

起始状态是 `qwen3.5-4b`、`thinking off`，见 S2 的终端状态栏。用 `Ctrl+P` 在两个已配置模型中循环选择，然后用 `Shift+Tab` 循环思考级别。切换后的状态栏显示 `qwen3.5-2b` 和 `low`。测试图像时使用支持图像输入的 4B 配置。

![S3 切换至 Qwen 3.5 2B 及 Low](evidence/model-thinking.png)

## 4. 引用代码文件和粘贴图片

先新建 `context.ts`，其中 `export const buildBadge = "sparrow-624";`。用 `pi @context.ts` 把文件传给 Pi，并仅在提问中写变量名，要求输出实际值。Pi 的会话显示引用的文件内容，回复 `sparrow-624`。

![S4 使用 @ 引用代码文件](evidence/file-reference.png)

复制一张白底蓝圆的小 PNG，在 Windows Pi 中按 `Ctrl+V`。Pi 将剪贴板保存成临时 PNG，并把路径填入编辑器。把这个临时路径用 `pi @<路径>` 作为实际图片发送，再询问圆的主色。直接提交编辑器中的普通路径时，会话里只有路径文本，此时模型猜测了红色。用 `@` 指定附件后，会话记录中出现了 1 个图片块，模型实际回复是 “The main color of the circle is blue (specifically a royal blue or medium blue shade).” [原始测试图](evidence/image-input.png)

![S5a Pi 粘贴剪贴板并保存 PNG](evidence/clipboard-paste.png)

![S5 粘贴图片并识别颜色](evidence/clipboard-image.png)

## 5. 安装并试用扩展

在 [Pi Packages](https://pi.dev/packages) 选取 `@manuelstolze/pi-hello-world`。通过 `pi install npm:@manuelstolze/pi-hello-world@1.1.0` 安装，`pi list` 显示来源。重新启动 Pi 后，`[Extensions]` 区域列出了这个扩展。输入 `/hello LiShouchong`，扩展返回带指定名称的问候。命令只演示 Pi 扩展的本地通知功能，无需外部服务配置。[扩展源码与说明](https://github.com/manuelstolze/pi-integrations/tree/main/packages/hello-world)

![S6a 扩展安装和清单](evidence/plugin-install.png)

![S6b 扩展加载与实际命令结果](evidence/plugin-use.png)
