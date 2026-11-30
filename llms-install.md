# Installing the Musikalis MCP server (for AI agents such as Cline)

Musikalis is a **hosted remote MCP server**. There is nothing to clone, build or run locally.

- Endpoint: `https://musikalis.com/api/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 (dynamic client registration) **or** a Musikalis API key sent as a Bearer token

## Steps

1. Ask the user to sign in (or sign up, free) at https://musikalis.com and create an API key in **Settings → API Keys** (https://musikalis.com/settings/apikeys). The key is shown once; ask the user to paste it.
2. Add the server to the MCP settings file (for Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "musikalis": {
      "type": "streamableHttp",
      "url": "https://musikalis.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MUSIKALIS_API_KEY"
      }
    }
  }
}
```

   If the client supports OAuth for remote servers, the `headers` block can be left out: the client registers itself and the user signs in to Musikalis in the browser.
3. Check the connection by calling `get_account` (read-only). It returns the credit balance and plan.

## Tools

- `create_song`, `get_song`, `list_songs`, `get_account`: make songs with vocals from a description or lyrics.
- `estimate_music_video_cost`, `create_music_video`, `get_music_video`: price and make a story music video from a song (needs a plan; free preview is on the website).

`create_song` and `create_music_video` spend the user's Musikalis credits: confirm with the user before calling them. Full guide: https://musikalis.com/mcp
