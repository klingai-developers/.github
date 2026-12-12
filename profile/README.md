![Kling AI Developers · 可灵开发者](https://raw.githubusercontent.com/klingai-developers/.github/main/banner.png)

Build image and video workflows with Kling AI. Connect your AI assistant through MCP, run tasks from the command line, or integrate the API into your app.

用可灵生成图片和视频。你可以通过 MCP 连接 AI 助手，用命令行批量处理任务，或通过 API 将生成能力接入自己的应用。

## Get started · 快速开始

Choose the website you sign in to. Each region has its own credits and tasks.  
按平时登录可灵的网站选择入口。两个区域的灵感值和任务各自独立。

| Account · 登录网站 | AI assistant · AI 助手 | Terminal · 命令行 | Apps · 应用开发 |
| --- | --- | --- | --- |
| Global · [kling.ai](https://kling.ai/) | [MCP setup](https://klingai-developers.github.io/kling-ai-mcp/connect.html) | [CLI guide](https://kling.ai/app/mcp/guide) | [API quickstart](https://kling.ai/document-api/guides/get-started/quick-start) |
| 中国区 · [klingai.com](https://klingai.com/) | [配置 MCP](https://klingai-developers.github.io/kling-ai-mcp/connect-zh.html) | [命令行指南](https://klingai.com/app/mcp/guide) | [API 快速入门](https://klingai.com/document-api/guides/get-started/quick-start) |

## Kling AI MCP · 可灵 MCP

[Claude Code](https://klingai-developers.github.io/kling-ai-mcp/claude-code.html) · [Google Antigravity](https://klingai-developers.github.io/kling-ai-mcp/antigravity.html) · [Codex](https://klingai-developers.github.io/kling-ai-mcp/codex.html) · [ChatGPT](https://klingai-developers.github.io/kling-ai-mcp/chatgpt.html) · [VS Code](https://klingai-developers.github.io/kling-ai-mcp/vscode.html) · [豆包验连](https://klingai-developers.github.io/kling-ai-mcp/doubao-zh.html#verify) · [中文接入指南](https://klingai-developers.github.io/kling-ai-mcp/zh.html)

For manual setup, add one **Streamable HTTP** server and sign in with **OAuth**. Skip this step if the plugin already configured your client.  
手动配置时，添加一个 **Streamable HTTP** 服务并通过 **OAuth** 授权。插件已完成配置时可直接验连。

- **Global** `https://kling.ai/mcp/plugin`
- **中国区** `https://klingai.com/mcp/plugin`

After sign-in, try this prompt and check the tool result for a model name.  
授权后发送下面的指令，展开工具调用记录，确认返回了可用模型。

> Check my Kling AI connection and list one available video model. Do not upload files or generate media.
>
> 请用可灵只读检查连接，列出一个可用的视频模型。不要上传文件或生成作品。

**Example · 示例**　[Turn a product photo into a video](https://klingai-developers.github.io/kling-ai-mcp/image-to-video.html) · [用一张商品图制作视频](https://klingai-developers.github.io/kling-ai-mcp/image-to-video-zh.html)

## Developer support · 开发者支持

[Connection troubleshooting](https://klingai-developers.github.io/kling-ai-mcp/troubleshooting.html) · [授权与连接排查](https://klingai-developers.github.io/kling-ai-mcp/troubleshooting-zh.html) · [Report a guide issue · 反馈文档问题](https://github.com/klingai-developers/kling-ai-mcp/issues)

For setup issues, include the client, account region and a redacted error message.  
反馈接入问题时，请注明客户端、账号区域和脱敏后的错误信息。
