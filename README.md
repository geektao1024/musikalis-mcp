<p align="center">
  <a href="https://musikalis.com"><img src="assets/logo.png" alt="Musikalis" width="96" height="96"></a>
</p>

<h1 align="center">Musikalis for AI assistants</h1>

<p align="center">
  Make songs with vocals and music videos from ChatGPT, Claude, Claude Code, Cursor, VS Code or Codex.
  <br>
  <a href="https://musikalis.com">Website</a> ·
  <a href="https://musikalis.com/mcp">MCP guide</a> ·
  <a href="https://musikalis.com/ai-music-video">AI music video</a> ·
  <a href="README.zh-CN.md">中文说明</a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.musikalis/musikalis"><img src="https://glama.ai/mcp/connectors/com.musikalis/musikalis/badges/score.svg" alt="Musikalis MCP connector on Glama"></a>
</p>

[Musikalis](https://musikalis.com) is an AI music generator. It makes complete songs with vocals from a description or your own lyrics, and turns songs into story music videos. This repository has what an AI assistant needs to use it:

- **[MCP server](mcp/README.md)** at `https://musikalis.com/api/mcp`. Your assistant makes songs on your Musikalis account. You sign in with OAuth; no API key needed.
- **Two agent skills:**
  - [`make-song`](skills/make-song/SKILL.md): write a song (description or full lyrics), make it through the MCP server and hand back the MP3 links.
  - [`music-video-storyboard`](skills/music-video-storyboard/SKILL.md): plan a story music video for a song: story, cast, look, character sheet and cover prompts, and a shot list in segments of up to 15 seconds.
- **A Claude Code plugin** that installs the server and both skills in one step.

## Install

### Claude Code plugin

```text
/plugin marketplace add geektao1024/musikalis-mcp
/plugin install musikalis@musikalis
```

Restart Claude Code, run `/mcp`, pick `musikalis` and sign in.

### Skills for other agents

```sh
npx skills add geektao1024/musikalis-mcp
```

This uses the open [skills](https://github.com/vercel-labs/skills) installer and works with Claude Code, Codex, Cursor and other agents that read `SKILL.md`. You can also copy the folders in [`skills/`](skills) into your agent's skills directory. The `make-song` skill needs the MCP server below.

### MCP server only

| App | How |
| --- | --- |
| Claude (web, desktop) | Settings → Connectors → Add custom connector → `https://musikalis.com/api/mcp` |
| ChatGPT | Settings → Apps → developer mode → create an app with `https://musikalis.com/api/mcp` and OAuth |
| Claude Code | `claude mcp add --transport http musikalis https://musikalis.com/api/mcp`, then `/mcp` |
| Codex | `codex mcp add musikalis --url https://musikalis.com/api/mcp`, then `codex mcp login musikalis` |
| Cursor | [![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=musikalis&config=eyJ1cmwiOiJodHRwczovL211c2lrYWxpcy5jb20vYXBpL21jcCJ9) |
| VS Code | [![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Musikalis-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=musikalis&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmusikalis.com%2Fapi%2Fmcp%22%7D) |

Windsurf, Gemini CLI, API keys and the full tool reference: [mcp/README.md](mcp/README.md).

## What to ask

- "Write a cheerful birthday song for my sister Mia. She loves cats."
- "Turn these lyrics into a slow piano ballad with male vocals: …"
- "Make a lo-fi instrumental for studying, about two minutes."
- "Plan a 9:16 music video for my latest song. I'll be the main character."
- "How many Musikalis credits do I have left?"

## Make a song

The MCP server has seven tools: `create_song`, `get_song`, `list_songs`, `get_account`, `estimate_music_video_cost`, `create_music_video` and `get_music_video`. One song request gives two versions in about one to three minutes. `create_music_video` turns one of your songs into a story music video (story, character, cover and a 15-second lip-synced preview, 16:9 or vertical 9:16; needs a plan), and `get_music_video` returns the preview and the page where the whole song is unlocked. The `make-song` skill tells the assistant when to write the lyrics itself, how to write the style line, how long to wait between checks and when to warn about commercial use.

## Plan a music video

<p align="center">
  <img src="assets/story-mv.webp" alt="Four shots of the same singer, in the same green velvet suit, in four places" width="720">
</p>

The `music-video-storyboard` skill writes the plan that Story MV on Musikalis is built from. It cuts the song into segments of up to 15 seconds, gives every segment three to five shots that follow the lyrics, and writes the prompts for a character sheet and a cover. The character sheet is what keeps the same face and outfit in every clip:

<p align="center">
  <img src="assets/character-sheet.webp" alt="A portrait of one character linked to three film frames of him on stage, on a beach and in a car" width="720">
</p>

The skill works with any image and video model. To get the finished video with lip-sync, subtitles and the title, paste the plan's direction into [Musikalis AI Music Video](https://musikalis.com/ai-music-video). For a song made on Musikalis, `https://musikalis.com/ai-music-video?song=<song_id>` opens the video maker with that song picked. You see a 15-second preview and the price before you make the whole video.

See the [worked example](skills/music-video-storyboard/references/example.md).

## Credits and licensing

- Songs and videos use credits on your Musikalis account, the same as on the website. New accounts get free credits. [Plans and credits](https://musikalis.com/pricing).
- Songs made during an active paid subscription may be used commercially, and that stays valid after the subscription ends. Songs made with free credits or credit packs are for personal, non-commercial use. [Commercial license](https://musikalis.com/commercial-license).
- Assistants can make and read songs on the account you connect. They cannot delete songs, buy credits or see other accounts. Disconnect an app any time in Settings → API Keys → Connected apps.

## Links

- Website: [musikalis.com](https://musikalis.com)
- [AI music generator](https://musikalis.com/ai-music-generator) · [AI music video](https://musikalis.com/ai-music-video) · [Lyrics generator](https://musikalis.com/lyrics-generator) · [All tools](https://musikalis.com/tools)
- MCP: [guide](https://musikalis.com/mcp) · [Markdown for agents](https://musikalis.com/mcp.md) · Registry name `com.musikalis/musikalis`
- Support: support@musikalis.com

## License

The skills, prompts and docs in this repository are under the [MIT License](LICENSE). Using the Musikalis service is covered by its [terms of service](https://musikalis.com/terms-of-service).
