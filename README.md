# ClipLink MCP · Douyin & WeChat Channels video downloader

**Paste a share link. Get an MP4 you can save locally.** ClipLink checks the video and audio before returning a direct Baidu BOS URL. Try one public video per public IP without signing up or providing an API key, subject to daily capacity.

[Try ClipLink](https://apps.xfeixie.com/cliplink/) · [Account and credits](https://apps.xfeixie.com/cliplink/#account) · [Server manifest](server.json)

## 抖音与微信视频号解析下载

粘贴抖音短链接、整段分享文案或微信视频号链接，得到可下载的 MP4 地址、分辨率、时长、字节数和音轨检测结果。每个公网 IP 在两个平台合计免费试用一个视频，受全站每日额度限制。无需在本地安装浏览器、Python 或 FFmpeg。仅限有权下载的公开视频。

在支持 Streamable HTTP 的 AI 客户端中添加下方远程 MCP 地址。可以直接问「请把这条微信视频号链接转成 MP4，检查音轨后给我下载地址」。试用结束后打开账户页，按页面提示用邮箱登录。付费开放后可购买次数，复制 API Key 到客户端密钥设置。不要在聊天窗口发送密钥。

## Connect in Cursor, VS Code or Claude Code

Choose a **remote Streamable HTTP** server and use this endpoint.

```text
https://apps.xfeixie.com/cliplink/mcp
```

For clients using an mcpServers configuration:

```json
{"mcpServers":{"cliplink":{"url":"https://apps.xfeixie.com/cliplink/mcp"}}}
```

Ask “Download this Douyin clip and give me its MP4 link, dimensions and duration.” Paste an authorized link from v.douyin.com, www.douyin.com/video/ or weixin.qq.com/sph/.

| Tool | Input | Result |
| --- | --- | --- |
| get_quota | None | Remaining trial, credits, availability of sales and the account URL. Free to call. |
| resolve_video | share, optional requestId | Direct MP4 URL, width, height, duration in seconds, bytes and hasAudio. |

Reuse an 8–100 character requestId on the same account or anonymous IP when retrying the same link. The download URL is accessible to anyone who receives it. Save it promptly and keep it private. The service sends the extracted link or work ID to a media provider and uploads verified media to Baidu BOS. Use only public content you are authorized to download. No private accounts or login cookies. Up to 128 MiB and 30 minutes. Video without an audio track is rejected. Failed jobs restore the reserved credit.

## Trial and payment

A second anonymous video returns FREE_TRIAL_USED with an account link. Open the link to check checkout availability, sign in by email, then buy credits when available. For paid requests, store your key in the client's secret manager and configure the Authorization header as Bearer followed by the secret. Never paste it into a conversation or URL. A successful authenticated video costs one credit. See the live account page for payment availability.

This repository contains the public connector configuration and usage guide for a hosted service. The MIT license applies to these files. The service implementation is private.
