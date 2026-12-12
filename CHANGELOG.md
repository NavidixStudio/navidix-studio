# Navidix Studio — Engineering Changelog & Feature Spotlights

> Focused engineering breakdowns highlighting flagship capabilities built solo inside [**Navidix Studio**](https://navidixstudio.com/studio.html) — sharing the product problem, architecture, and creative workflow without exposing private backend internals.

---

## `v2026.12` — Spotlight #02: OAuth 2.1 Remote MCP Server, Atomic Ledger & Dec 2026 Flagship Wave (Dec 2026)

- **Deep Dive:** [`spotlights/02-remote-mcp-oauth21-and-dec-2026-wave.md`](./spotlights/02-remote-mcp-oauth21-and-dec-2026-wave.md)
- **What Shipped:**
  - Verified **Streamable HTTP Remote MCP Server (`OAuth 2.1 + PKCE`)** registered under `com.navidixstudio/navidix-studio`, verified healthy (24 tools) on [Glama](https://glama.ai/mcp/connectors/com.navidixstudio.api/navidix-studio), and merged into [`TensorBlock/awesome-mcp-servers`](https://github.com/TensorBlock/awesome-mcp-servers)
  - Scaled backend to **72 modular services** and **2,165+ solo production commits** across the bilingual `EN / FA` platform
  - Day-one integration of December 2026 flagships: **`GPT-6.3 Astra`**, **`FLUX 3.1 Video & Image`**, **`Gemini Nano Banana 3`** (4K + transparent PNG), **`HappyWan Prime`** (up to 45s cinema), **`Seedance 2.5`**, **`GLM 5.4`**, **`MiniMax M4`**, and **`Recraft V2`**
  - Expanded Visual Style DNA Library to **578 curated visual styles** (`navidixstudio.com/en/prompts.html`)
  - Released MIT single-file community tools: [`ai-production-budget-calculator`](https://github.com/NavidixStudio/ai-production-budget-calculator) and [`ai-prompt-model-workbench`](https://github.com/NavidixStudio/ai-prompt-model-workbench)

---

## `v2026.11-w1` — Spotlight #01: 60fps Code Logo Motion Studio & Cinema Pipeline (Nov 2026)

- **Deep Dive:** [`spotlights/01-60fps-logo-motion-and-cinema-pipeline.md`](./spotlights/01-60fps-logo-motion-and-cinema-pipeline.md)
- **What Shipped:**
  - Dual-tab **Logo Design & Code Motion Studio** (`1. 60fps Logo Motion & Agent` + `2. Vector SVG & Logo Design`)
  - Live **60fps Stage Preview** with `16:9 Wide`, `9:16 Reels`, `4:5 Post`, `1:1 Square` framing and `1080P Full HD` / `2K QHD` export
  - **Audio-Reactive Motion Sync** (`Dictate`, `Record Voiceover`, `AI Voiceover`, `Upload Audio`) directed by `Gemini 4 Neon` / `Claude Fable 5.2`
  - 1-click **`Send to Cut Room`** bridge feeding rendered motion clips directly into our browser-native multi-track NLE Video Editor

---

## Upcoming Engineering Spotlights

- **`v2026.12-w3` — Inside Cut Room:** Engineering a multi-track NLE video editor directly in browser JS
- **`v2026.12-w4` — Film Room Continuity:** Structured `Projects → Characters / Shots / Visual Styles` for multi-shot AI filmmaking
- **`v2027.01-w1` — Audio, Music & Persian TTS Studio:** Unifying `Google Lyria 3 Pro`, `ElevenLabs v4`, `Gemini 3.8 TTS`, and Drama SFX with waveform playback
