<p align="center">
  <a href="https://musikalis.com"><img src="assets/logo.png" alt="Musikalis" width="96" height="96"></a>
</p>

<h1 align="center">在 AI 助理里用 Musikalis</h1>

<p align="center">
  在 ChatGPT、Claude、Claude Code、Cursor、VS Code 或 Codex 里做带人声的歌，给歌写音乐视频方案。
  <br>
  <a href="https://musikalis.com">官网</a> ·
  <a href="https://musikalis.com/mcp">MCP 说明</a> ·
  <a href="https://musikalis.com/ai-music-video">AI 音乐视频</a> ·
  <a href="README.md">English</a>
</p>

[Musikalis](https://musikalis.com) 是 AI 音乐生成器：用一句描述或你自己写的歌词做出带人声的完整歌曲，也能把歌做成有剧情的音乐视频（MV）。这个仓库放的是 AI 助理要用它时需要的东西：

- **[MCP 服务](mcp/README.md)**，地址 `https://musikalis.com/api/mcp`。助理用你的 Musikalis 账号做歌，OAuth 登录，不需要 API key。
- **两个 skill：**
  - [`make-song`](skills/make-song/SKILL.md)：写歌（一句描述或完整歌词），通过 MCP 生成，把 MP3 链接交给你。
  - [`music-video-storyboard`](skills/music-video-storyboard/SKILL.md)：给一首歌写 MV 方案：故事、角色、画面风格、角色四视图和封面的提示词，以及按 15 秒一段切好的分镜表。
- **Claude Code 插件**：一次装好 MCP 服务和两个 skill。

## 安装

### Claude Code 插件

```text
/plugin marketplace add geektao1024/musikalis-mcp
/plugin install musikalis@musikalis
```

重启 Claude Code，运行 `/mcp`，选 `musikalis` 登录。

### 其他 agent 只装 skill

```sh
npx skills add geektao1024/musikalis-mcp
```

用的是开源的 [skills](https://github.com/vercel-labs/skills) 安装器，Claude Code、Codex、Cursor 等能读 `SKILL.md` 的 agent 都能用。也可以直接把 [`skills/`](skills) 里的文件夹复制到 agent 的 skills 目录。`make-song` 需要配合下面的 MCP 服务。

### 只接 MCP 服务

| 应用 | 方法 |
| --- | --- |
| Claude（网页、桌面版） | 设置 → Connectors → Add custom connector → `https://musikalis.com/api/mcp` |
| ChatGPT | 设置 → Apps → 开发者模式 → 用 `https://musikalis.com/api/mcp` 和 OAuth 新建应用 |
| Claude Code | `claude mcp add --transport http musikalis https://musikalis.com/api/mcp`，再运行 `/mcp` |
| Codex | `codex mcp add musikalis --url https://musikalis.com/api/mcp`，再运行 `codex mcp login musikalis` |
| Cursor | [![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=musikalis&config=eyJ1cmwiOiJodHRwczovL211c2lrYWxpcy5jb20vYXBpL21jcCJ9) |
| VS Code | [![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Musikalis-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=musikalis&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmusikalis.com%2Fapi%2Fmcp%22%7D) |

Windsurf、Gemini CLI、API key 用法和完整的工具说明见 [mcp/README.md](mcp/README.md)（英文）。

## 可以这样说

- “给我妹妹 Mia 写一首欢快的生日歌，她喜欢猫。”
- “把这段歌词做成男声慢板钢琴抒情歌：……”
- “做一首两分钟左右、适合学习时听的 lo-fi 纯音乐。”
- “给我最新那首歌写一个竖屏 9:16 的 MV 方案，主角是我。”
- “我的 Musikalis 积分还剩多少？”

## 做歌

MCP 服务有四个工具：`create_song`、`get_song`、`list_songs`、`get_account`。一次请求出两个版本，大约一到三分钟。`make-song` 告诉助理什么时候该自己写歌词、风格描述怎么写、隔多久查一次进度、什么时候要提醒商用授权。

## 写 MV 方案

<p align="center">
  <img src="assets/story-mv.webp" alt="同一位歌手穿着同一套绿色丝绒西装出现在四个场景里" width="720">
</p>

`music-video-storyboard` 写的就是 Musikalis 故事 MV 的那份方案：把歌切成每段不超过 15 秒，每段按歌词排 3 到 5 个镜头，再写好角色四视图和封面的提示词。四视图能让每个片段里人物的脸和衣服保持一致：

<p align="center">
  <img src="assets/character-sheet.webp" alt="一张人物肖像连到三张胶片：他在舞台上、海边和车里" width="720">
</p>

这个 skill 配任何图片和视频模型都能用。要直接拿到对好口型、带字幕和片头标题的成片，把方案里的“导演说明”贴到 [Musikalis AI 音乐视频](https://musikalis.com/ai-music-video)。在 Musikalis 上做的歌，打开 `https://musikalis.com/ai-music-video?song=<song_id>` 会直接选好这首歌。先出 15 秒试看并显示整首的价格，确认后再做整首。

完整示例见 [references/example.md](skills/music-video-storyboard/references/example.md)（英文）。

## 积分与授权

- 做歌和做视频用的是你 Musikalis 账号里的积分，和网站上一样。新账号注册送积分。[方案与积分](https://musikalis.com/pricing)。
- 付费订阅期间生成的歌可以商用，订阅结束后依然有效。用免费积分或积分包生成的歌只限个人非商业使用。[商用授权说明](https://musikalis.com/commercial-license)。
- 助理只能在你连接的账号里做歌、读歌，不能删歌、买积分或查看别人的账号。随时可以在 设置 → API Keys → Connected apps 里断开。

## 链接

- 官网：[musikalis.com](https://musikalis.com)
- [AI 音乐生成器](https://musikalis.com/ai-music-generator) · [AI 音乐视频](https://musikalis.com/ai-music-video) · [AI 写歌词](https://musikalis.com/lyrics-generator) · [全部工具](https://musikalis.com/tools)
- MCP：[说明页](https://musikalis.com/mcp) · [给 AI 读的 Markdown 版](https://musikalis.com/mcp.md) · Registry 名称 `com.musikalis/musikalis`
- 客服：support@musikalis.com

## 许可

本仓库里的 skill、提示词和文档使用 [MIT 许可](LICENSE)。使用 Musikalis 服务适用其[服务条款](https://musikalis.com/terms-of-service)。
