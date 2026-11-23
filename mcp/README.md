# Musikalis MCP server

A remote MCP server that lets AI assistants make songs on a user's [Musikalis](https://musikalis.com) account. Each request returns two versions of a song, with vocals or instrumental, in about one to three minutes, with MP3 links and cover art.

| | |
| --- | --- |
| Server URL | `https://musikalis.com/api/mcp` |
| Transport | Streamable HTTP, stateless (MCP 2025-06-18 and later) |
| Sign-in | OAuth 2.1 with dynamic client registration; no API key needed |
| Protected resource metadata | `https://musikalis.com/.well-known/oauth-protected-resource/api/mcp` |
| API key (header-only clients) | `Authorization: Bearer <key>`, key from [Settings → API Keys](https://musikalis.com/settings/apikeys) |
| Official MCP Registry | [`com.musikalis/musikalis`](https://registry.modelcontextprotocol.io/v0/servers?search=com.musikalis/musikalis) ([server.json](server.json)) |
| Guide on the website | [musikalis.com/mcp](https://musikalis.com/mcp) |

## Connect

The first time a tool runs, your app opens a Musikalis sign-in page. Sign in or create an account (new accounts get free credits), then allow access.

### Claude (web and desktop)

Settings → Connectors → **Add custom connector** → paste `https://musikalis.com/api/mcp` → sign in to Musikalis → **Allow**.

### ChatGPT

Settings → Apps → **Advanced settings** → turn on developer mode → **Create app** → enter `https://musikalis.com/api/mcp`, choose OAuth → sign in to Musikalis.

### Claude Code

```sh
claude mcp add --transport http musikalis https://musikalis.com/api/mcp
```

Then run `/mcp`, pick `musikalis` and sign in. The [plugin](../README.md#claude-code-plugin) adds the server and both skills in one step.

### Codex

```sh
codex mcp add musikalis --url https://musikalis.com/api/mcp
codex mcp login musikalis
```

### Cursor

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=musikalis&config=eyJ1cmwiOiJodHRwczovL211c2lrYWxpcy5jb20vYXBpL21jcCJ9)

Or add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "musikalis": { "url": "https://musikalis.com/api/mcp" }
  }
}
```

### VS Code

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Musikalis-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=musikalis&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmusikalis.com%2Fapi%2Fmcp%22%7D)

Or add it to `.vscode/mcp.json`:

```json
{
  "servers": {
    "musikalis": { "type": "http", "url": "https://musikalis.com/api/mcp" }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "musikalis": { "serverUrl": "https://musikalis.com/api/mcp" }
  }
}
```

### Gemini CLI

`~/.gemini/settings.json`, then run `/mcp auth musikalis`:

```json
{
  "mcpServers": {
    "musikalis": { "httpUrl": "https://musikalis.com/api/mcp" }
  }
}
```

### Clients without OAuth

Create a key in [Settings → API Keys](https://musikalis.com/settings/apikeys) and send it as a header. Treat the key like a password: anyone who has it can spend the account's credits.

```json
{
  "mcpServers": {
    "musikalis": {
      "url": "https://musikalis.com/api/mcp",
      "headers": { "Authorization": "Bearer <your API key>" }
    }
  }
}
```

With Codex, keep the key in an environment variable: `codex mcp add musikalis --url https://musikalis.com/api/mcp --bearer-token-env-var MUSIKALIS_API_KEY`.

## Tools

### `create_song`

Starts a song (two versions) and returns a `task_id`. Spends credits.

| Parameter | Type | Notes |
| --- | --- | --- |
| `description` | string, up to 3,000 | Quick mode: describe the song; Musikalis writes the lyrics. |
| `lyrics` | string, up to 5,000 | Custom mode: full lyrics with section tags such as `[Verse]`, `[Chorus]`, `[Bridge]`. Needs `title` and `style`. |
| `title` | string, up to 80 | Required in custom mode. |
| `style` | string, up to 1,000 | Genre, instruments, tempo and voice. Required in custom mode; added to the description in quick mode. |
| `instrumental` | boolean | No vocals. With a description it stays in quick mode; without one it needs `title` and `style`. |
| `quality` | `standard` \| `fast` \| `creative` | `standard` by default. `fast` picks its own length. `creative` needs a paid plan. |
| `duration_seconds` | integer, 0–360 | Custom mode only. 0 or omitted fits the length to the lyrics. |
| `vocal_gender` | `male` \| `female` | Preferred singing voice. |

Returns `task_id`, `status`, `credits_charged` and `credits_remaining`. The same request sent again within ten minutes returns the first task with `replayed: true` and charges nothing, unless that task failed.

### `get_song`

`task_id` → `status`: `queued`, `generating`, `ready` or `failed`. When ready:

```json
{
  "task_id": "…",
  "status": "ready",
  "songs": [
    {
      "song_id": "…",
      "title": "Mia's Birthday",
      "audio_url": "https://…/song.mp3",
      "cover_url": "https://…/cover.jpg",
      "duration_seconds": 164,
      "style": "warm acoustic pop, female vocals",
      "created_at": "2026-11-23T12:00:00.000Z",
      "lyrics": "[Verse]\n…"
    }
  ],
  "library_url": "https://musikalis.com/music-library"
}
```

A failed task refunds its credits automatically.

### `list_songs`

`limit` (1–20, default 10) → the latest songs in the library, newest first, without lyrics.

### `get_account`

No parameters → `credits`, `plan`, `song_cost_credits`, `songs_affordable`, `creative_quality_available`, `commercial_use_for_new_songs`, `license_note`, `pricing_url`, `license_url`.

## Typical flow

1. `get_account`: enough credits? Commercial use allowed?
2. `create_song`, once.
3. Wait about a minute, then `get_song` every 20 to 30 seconds until `ready` or `failed`.
4. Share both versions' `audio_url` with the user.

The [`make-song`](../skills/make-song/SKILL.md) skill walks an agent through this, including how to write lyrics and the style line.

## Credits, licensing and privacy

- Songs cost the same credits as on the website and are saved to the user's library. [Plans and credits](https://musikalis.com/pricing).
- Songs made during an active paid subscription may be used commercially, and that stays valid after the subscription ends. Songs made with free credits or credit packs are for personal, non-commercial use. [Commercial license](https://musikalis.com/commercial-license).
- The assistant never sees the user's password or payment details. It can make and read songs on the connected account only. It cannot delete songs, buy credits or see other accounts.
- To disconnect an app: Settings → API Keys → Connected apps on musikalis.com.
- [Privacy policy](https://musikalis.com/privacy-policy) · Support: support@musikalis.com

## Troubleshooting

| What you see | What to do |
| --- | --- |
| `401` or "unauthorized" | Sign in again from the app's MCP or connector settings. If you disconnected the app on musikalis.com, connect it again. |
| "Not enough credits" | Check `get_account`. Credits and plans are on the [pricing page](https://musikalis.com/pricing). |
| "The creative quality is not included" | Use `standard` or `fast`, or subscribe. |
| "Too many requests" | Wait a few seconds. `create_song` accepts one request every three seconds per account. |
| "No song task with this id" | Use the `task_id` returned by `create_song` on the same account. |
| Status stays `generating` for more than five minutes | Keep polling a little longer. If it still has not finished, the song will appear in the library when it does. |
