---
name: navidix-studio
description: Connect Claude Code, Cursor, Codex, ChatGPT, or any MCP-compatible agent to Navidix Studio's remote MCP server (470+ models) for 4K image generation/editing, cinematic AI video with native audio, TTS voiceovers & Lyria 3 music, DOCX/PDF export, and studio project management.
homepage: https://navidixstudio.com/en/
mcp_server: https://api.navidixstudio.com/v1/mcp
---

# Navidix Studio — Official Remote MCP Skill

Use this skill to connect any MCP-capable AI agent (Claude, Claude Code, ChatGPT, Cursor, VS Code, Windsurf, Codex) directly to **Navidix Studio** via its production **Streamable HTTP MCP** endpoint with **OAuth 2.1 + PKCE**.

## Connection Endpoint

- **Remote MCP Server (Streamable HTTP):** `https://api.navidixstudio.com/v1/mcp`
- **OAuth 2.1 Discovery (RFC 9728 / RFC 8414):**
  - `https://api.navidixstudio.com/.well-known/oauth-protected-resource`
  - `https://api.navidixstudio.com/.well-known/oauth-authorization-server`
- **Dynamic Client Registration (RFC 7591):** `https://api.navidixstudio.com/v1/oauth/register`
- **Documentation & API Keys:** `https://navidixstudio.com/en/studio.html#connectors`

## Capabilities Exposed via MCP

| Tool | Scope | Capability |
| :--- | :---: | :--- |
| `make_image` | `image` | Generate & edit 4K images (FLUX 3, GPT Image 2.6, Nano Banana 2.1, Qwen Image, Riverflow) |
| `make_video` | `video` | Generate text-to-video & image-to-video clips (Seedance 2.5/2.0, Veo 3.1, Omni 1.2, Kling 3.0) |
| `make_audio` | `audio` | Generate TTS voiceovers (ElevenLabs v4, Gemini 3.8 TTS, MiniMax Speech) & songs (Lyria 3) |
| `make_document` | `chat` | Export structured Markdown/HTML directly to `.docx`, `.pdf`, `.html`, `.csv`, or `.md` |
| `search_web` / `read_web_page` | `chat` | Live web research and full webpage extraction |
| `list_projects` / `save_to_project` | `*` | File generated media assets directly into Navidix Studio projects |
| GitHub & Code tools | `code` | Inspect repos, stage diffs, commit branches, check CI, and open pull requests |

## Quick Setup (Claude Code / Cursor / Windsurf)

Add the remote MCP server directly to your client configuration (OAuth 2.1 triggers automatically, or supply a scoped `nvx_live_...` Bearer API key from [Navidix Studio Connectors](https://navidixstudio.com/en/studio.html#connectors)):

```json
{
  "mcpServers": {
    "navidix-studio": {
      "type": "streamable-http",
      "url": "https://api.navidixstudio.com/v1/mcp"
    }
  }
}
```

## Security & Billing

- Authentication supports **OAuth 2.1 + PKCE S256** with granular scopes (`image`, `video`, `audio`, `chat`, `code`, `connectors`) and optional per-connection **daily credit spend ceilings**.
- Every paid media tool enforces atomic reservation, hold, and settlement against the authenticated user's Navidix Studio wallet.
- Privacy Policy: `https://navidixstudio.com/en/privacy.html` · Terms: `https://navidixstudio.com/en/terms.html`
