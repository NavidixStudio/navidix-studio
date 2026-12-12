<div align="center">

<img src="./assets/product-hunt/00_icon_navidix_512.png" alt="Navidix Studio Emblem" width="92" />

# Navidix Studio — 470+ AI Models, Browser NLE & Remote MCP Server

**All-in-One Multimodal AI Operating System Built 100% Solo — Live in English & Persian (`EN / FA`)**

[![Live Platform](https://img.shields.io/badge/Live_Studio-navidixstudio.com-E5202A?style=for-the-badge)](https://navidixstudio.com/en/)
[![Official MCP Registry](https://img.shields.io/badge/Official_MCP_Registry-com.navidixstudio-10B981?style=for-the-badge)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.navidixstudio)
[![Glama MCP Verified](https://img.shields.io/badge/Glama_MCP-Verified_24_Tools-2B6CFF?style=for-the-badge)](https://glama.ai/mcp/connectors/com.navidixstudio.api/navidix-studio)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-NavidixStudio-F59E0B?style=for-the-badge)](https://huggingface.co/NavidixStudio)
[![YouTube Demo](https://img.shields.io/badge/Watch_Demo-60s_Tour-FF0000?style=for-the-badge)](https://youtu.be/xSqYyIP_k40)
[![Solo Commits](https://img.shields.io/badge/Solo_Commits-2%2C165%2B-D8A458?style=for-the-badge)](./MILESTONES.md)

*Designed, engineered, and operated solo by [**Mohammad Navidi**](https://github.com/NavidixStudio) — Founder, AI Film Director & Solo Full-Stack AI Systems Architect.*

<br/>

<a href="https://youtu.be/xSqYyIP_k40">
  <img src="./assets/product-hunt/01_hero_470_models.png" alt="Navidix Studio — 470+ Frontier AI Models in One Browser Studio (Click to Watch 60s Demo)" width="96%" />
</a>

<sub>▶ Click the banner above to watch the <b>60-second live studio demo</b> (<a href="https://youtu.be/xSqYyIP_k40">youtu.be/xSqYyIP_k40</a>)</sub>

</div>

---

## Remote MCP Server — Use Navidix Inside Claude, Cursor, VS Code & ChatGPT

Navidix Studio ships a live, domain-verified **Streamable HTTP Remote MCP Server** with **OAuth 2.1 + PKCE** (`RFC 7591` Dynamic Client Registration & `RFC 9728` Protected Resource Metadata) — officially registered on the **Model Context Protocol Registry** under verified domain ownership:

- **Verified Registry Namespace:** [`com.navidixstudio/navidix-studio`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.navidixstudio) *(HTTP Ed25519 domain proof at `https://navidixstudio.com/.well-known/mcp-registry-auth`)*
- **Live MCP Endpoint & Docs Hub:** `https://api.navidixstudio.com/v1/mcp` · [**MCP Setup Guide (`EN`)**](https://navidixstudio.com/en/mcp.html)
- **Listed & Verified On:** [Glama MCP Directory (24 Tools · Healthy)](https://glama.ai/mcp/connectors/com.navidixstudio.api/navidix-studio) · [TensorBlock `awesome-mcp-servers`](https://github.com/TensorBlock/awesome-mcp-servers) · [Agensi Agent Skills](https://www.agensi.io/) · [Hugging Face (`NavidixStudio`)](https://huggingface.co/NavidixStudio)

### 1-Click Connect (Claude Code)

```bash
claude mcp add --transport http navidix-studio https://api.navidixstudio.com/v1/mcp
```

### Cursor / VS Code / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "navidix-studio": {
      "type": "http",
      "url": "https://api.navidixstudio.com/v1/mcp"
    }
  }
}
```

Once connected, your AI agent authenticates securely via browser OAuth 2.1 (zero manual API keys to paste) and unlocks 4K image generation (`FLUX 3.1 Image`, `Gemini Nano Banana 3`, `GPT Image 2.6`), multi-reference cinema video (`FLUX 3.1 Video`, `Seedance 2.5`, `HappyWan Prime`, `Gemini Omni 1.2 Flash`), voiceovers & 48kHz music (`Lyria 3 Pro`, `ElevenLabs v4`, `Gemini 3.8 TTS`), and DOCX/PDF/XLSX document exports directly inside your IDE or chat client.

---

## Why This Repository Exists

**Navidix Studio** ([`navidixstudio.com/en/`](https://navidixstudio.com/en/)) is a live, commercial, full-stack multimodal AI production operating system serving users in both **English and Persian (`EN / FA`)**. Because the production backend (multi-provider routing, atomic billing ledger, auth, and payment rails) is proprietary, this public repository serves as the **official engineering showcase, MCP manifest (`server.json`), architecture reference ([`ARCHITECTURE.md`](./ARCHITECTURE.md)), milestone log ([`MILESTONES.md`](./MILESTONES.md)), and engineering spotlight hub ([`CHANGELOG.md`](./CHANGELOG.md))**.

> **Open Resources & Engineering Spotlights:**
> - **Spotlight #02 (`v2026.12`):** [OAuth 2.1 Remote MCP Server, Atomic Zero-Loss Ledger & Dec 2026 Flagship Wave](./spotlights/02-remote-mcp-oauth21-and-dec-2026-wave.md)
> - **Spotlight #01 (`v2026.11`):** [60fps Code Logo Motion Studio, Multi-Track NLE Cut Room & Film Room Continuity](./spotlights/01-60fps-logo-motion-and-cinema-pipeline.md)
> - **Hugging Face Open Dataset:** [`NavidixStudio/navidix-visual-style-dna-sample`](https://huggingface.co/datasets/NavidixStudio/navidix-visual-style-dna-sample) — structured Visual Style DNA blueprints sampled from our **578-style** library

---

## Companion Open-Source Tools & 3D WebGL Labs (`MIT`)

| Repository | Focus | Live Link |
| :--- | :--- | :--- |
| [**`ai-production-budget-calculator`**](https://github.com/NavidixStudio/ai-production-budget-calculator) | Single-file MIT 4K AI video, photo, audio & live OpenRouter reverse-budget calculator (with 64% 4K upscale hack) | [Live Web App](https://navidixstudio.com/en/ai-cost-calculator.html) |
| [**`ai-prompt-model-workbench`**](https://github.com/NavidixStudio/ai-prompt-model-workbench) | Offline-first AI Prompt Builder, 337+ 2026 Model Finder & multilingual BPE token/API cost estimator | [Live Web App](https://navidixstudio.com/en/ai-prompt-builder.html) |
| [**`inside-a-3nm-cpu`**](https://github.com/NavidixStudio/inside-a-3nm-cpu) | Interactive 3D multi-scale 3nm CPU simulator in vanilla Three.js + real-time 48×48 Heat PDE FLIR solver | [Live 3D Lab](https://navidixstudio.com/explore/inside-a-cpu/?lang=en) |
| [**`geometry-of-meaning`**](https://github.com/NavidixStudio/geometry-of-meaning) | Interactive 3D WebGL lab visualizing LLM word embeddings, vector algebra & multi-layer Self-Attention | [Live 3D Lab](https://navidixstudio.com/explore/geometry-of-meaning/?lang=en) |
| [**`navidix-webgl-labs`**](https://github.com/NavidixStudio/navidix-webgl-labs) | 7 zero-build interactive 3D WebGL science & AI labs + procedural Three.js PBR texture generator | [All 7 Labs](https://navidixstudio.com/en/explore/) |
| [**`awesome-ai-cinema-prompts-2026`**](https://github.com/NavidixStudio/awesome-ai-cinema-prompts-2026) | Dec 2026 multimodal cinema, 4K photo, SVG & coding prompt blueprints + 578-style visual taxonomy | [Style Explorer](https://navidixstudio.com/en/prompts.html) |

---

## Studio Visual Tour — Six Core Workbenches

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://navidixstudio.com/studio.html#create"><img src="./assets/product-hunt/02_cinema_video_veo_seedance.png" alt="Cinema Video Production & Multi-Track Browser NLE Cut Room" /></a>
      <br/><b><a href="https://navidixstudio.com/studio.html#create">Cinema Video &amp; Multi-Track Browser NLE (Cut Room)</a></b>
      <br/><sub>FLUX 3.1 Video · Seedance 2.5 · HappyWan Prime · Gemini Omni 1.2 · Kling v3.0 · Multi-track timeline &amp; 4K export</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://navidixstudio.com/en/prompts.html"><img src="./assets/product-hunt/03_studio_4k_image_prompts.png" alt="4K Image Studio & 578 Visual Styles Library" /></a>
      <br/><b><a href="https://navidixstudio.com/en/prompts.html">4K Image Studio &amp; 578 Visual Style DNA Library</a></b>
      <br/><sub>FLUX 3.1 Image · Gemini Nano Banana 3 · GPT Image 2.6 · Recraft V4.1 SVG · 578 curated lighting &amp; style recipes</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://navidixstudio.com/studio.html#chat"><img src="./assets/product-hunt/04_code_reasoning_ecosystem.png" alt="380+ Frontier LLMs, Autonomous Agents & Code/Site Builder" /></a>
      <br/><b><a href="https://navidixstudio.com/studio.html#chat">380+ Frontier LLMs, Autonomous Agents &amp; Voice AI</a></b>
      <br/><sub>Claude Fable 5.2 · GPT-6.3 Astra · Gemini 4 Neon &amp; Carbon · DeepSeek V4.1 · GLM 5.4 · Qwen4 Max · Grok 4.7</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://glama.ai/mcp/connectors/com.navidixstudio.api/navidix-studio"><img src="./assets/product-hunt/05_remote_mcp_oauth21.png" alt="Live OAuth 2.1 Remote MCP Server for Claude, Cursor & ChatGPT" /></a>
      <br/><b><a href="https://navidixstudio.com/en/mcp.html">Remote MCP Server (OAuth 2.1 + PKCE)</a></b>
      <br/><sub>Verified <code>com.navidixstudio/navidix-studio</code> · Plug into Claude, Cursor, VS Code &amp; ChatGPT</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://navidixstudio.com/en/explore/"><img src="./assets/product-hunt/06_interactive_3d_webgl_labs.png" alt="Interactive 3D WebGL AI & Silicon Engineering Labs" /></a>
      <br/><b><a href="https://navidixstudio.com/en/explore/">Interactive 3D WebGL AI &amp; Hardware Labs</a></b>
      <br/><sub>Explore 3D LLM embeddings, transformer attention &amp; 3nm silicon architectures live in browser</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://navidixstudio.com/studio.html#audio"><img src="./assets/studio-audio-en.png" alt="Audio, 48kHz Music & Persian TTS Studio" /></a>
      <br/><b><a href="https://navidixstudio.com/studio.html#audio">Audio, 48kHz Music &amp; Voiceover Studio</a></b>
      <br/><sub>Google Lyria 3 Pro 48kHz · ElevenLabs v4 · Gemini 3.8 TTS · OpenAI GPT Audio · Studio Voice Cloning</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Click to inspect additional live workbench screenshots (60fps Logo Motion, Live Voice AI, Multi-Model Chat &amp; Styles)</b></summary>
<br/>
<table>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/studio-image-video-en.png" alt="Navidix Image & Motion Cinema Studio" />
      <br/><sub>Image &amp; Motion Cinema Studio (4K)</sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/studio-logo-motion-en.png" alt="Navidix 60fps Logo Design & Code Motion Studio" />
      <br/><sub>60fps Logo Design &amp; Code Motion Studio</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/studio-voice-ai-en.png" alt="Navidix Live Voice AI Cockpit" />
      <br/><sub>Live Conversational Voice AI Cockpit</sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/studio-chat-en.png" alt="Navidix Multi-Model AI Chat & Agents Workbench" />
      <br/><sub>Multi-Model Chat &amp; Autonomous Agents</sub>
    </td>
  </tr>
</table>
</details>

---

## Complete Feature Matrix — 12+ Studio Engines Built Solo

| Engine / Workbench | Key Capabilities Engineered | Flagship Models Supported (Dec 2026) |
| :--- | :--- | :--- |
| **1. Multi-Track NLE Video Editor (`Cut Room`)** | Browser-native non-linear video editing: multi-clip sequencing, trim/cut controls, transitions, audio & narration layering, synced subtitles & direct video export | Exports clips from `FLUX 3.1 Video`, `Seedance 2.5`, `HappyWan Prime`, `Omni 1.2`, `Logo Motion` |
| **2. Film Room & Storyboard Continuity** | Structured cinema production room (`Projects → Characters / Shots / Visual Styles`), shot sequencing, face/character identity lock, start/end keyframe transitions | `FLUX 3.1 Video` (multi-ref), `Seedance 2.5`, `HappyWan Prime` (up to 45s), `Gemini Omni 1.2 Flash`, `Kling v3.0 / O1` |
| **3. 60fps Logo Design & Code Motion Studio** | Pure editable SVG vector emblem generator + AI-directed **60fps procedural motion engine** with live stage preview, voiceover/audio-reactive sync, 1080p/2K export & *Send to Cut Room* | `Gemini 4 Neon`, `Claude Fable 5.2`, `GPT-6.2 Astra`, `Recraft V4.1 Pro Vector (SVG)` |
| **4. 4K Image & 578-Style DNA Console** | Multi-reference photo editing (up to 10 refs), 578 curated visual style blueprints, bilingual prompt enhancer, transparent PNG, crisp Persian & Latin typography, full-res lightbox viewer | `FLUX 3.1 Image` (4K), `Gemini Nano Banana 3` (4K), `GPT Image 2.6 Sunburst`, `Recraft V2`, `Riverflow v2.6`, `Qwen Image 2.1` |
| **5. Talking Avatar & 4K AI Upscaler** | Dedicated digital presenter lip-sync studio & print-ready ultra-sharp 4K upscaling/restoration room (including dedicated `Flux 3.1 4K` & `Nano Banana 3 4K` engines) | Dedicated lip-sync & 4K super-resolution engines |
| **6. Audio, Music & Persian TTS Studio** | Full 48kHz stereo songs, natural Persian narration, studio voice cloning, dramatic Foley & SFX tracks with built-in waveform player | `Google Lyria 3 Pro`, `ElevenLabs v4`, `Gemini 3.8 TTS`, `OpenAI GPT Audio`, `Navidix Persian TTS` |
| **7. Multi-Model Chat & Deep Reasoning** | Unified switching across 380+ LLMs, live web search with citations, pinned conversations, vertical message minimap, multimodal vision/PDF/video inputs | `Claude Fable 5.2`, `GPT-6.3 Astra`, `Gemini 4 Neon`, `Gemini 4 Carbon`, `DeepSeek V4.1`, `GLM 5.4`, `MiniMax M4`, `Qwen4 Max`, `Grok 4.7` |
| **8. Live Voice AI Cockpit** | Low-latency hands-free voice assistant with live web search toggle and selectable voice profiles | Real-time speech + frontier reasoning |
| **9. Autonomous Agents & Remote MCP Server** | Persistent multi-step workspaces + live **OAuth 2.1 Streamable HTTP MCP Server (`com.navidixstudio/navidix-studio`)** usable from Claude, Cursor, VS Code & ChatGPT | `Gemini 4 Neon`, `Claude Fable 5.2`, `GPT-6.3 Astra`, `Gemini 4 Carbon` |
| **10. 3D WebGL AI & Hardware Labs (`/en/explore/`)** | 7 interactive browser-native 3D simulations of LLM vector spaces, attention mechanics, physics & 3nm silicon chips | Pure WebGL / Three.js interactive labs |
| **11. Unified AI Gateway & Atomic Ledger** | **72 modular backend services**: multi-provider normalization, live catalog sync, health probing, **atomic credit reserve → settle → automatic refund on failed jobs** | 72 production backend services |
| **12. Synchronized Telegram Bot & Bilingual PWA** | Native mobile studio inside Telegram ([`@navidix_bot`](https://t.me/navidix_bot)) sharing live wallet & project history with the installable `EN / FA` PWA | Unified multi-channel state |

---

## High-Level System Architecture

Read [**`ARCHITECTURE.md`**](./ARCHITECTURE.md) for engineering design notes, [**`MILESTONES.md`**](./MILESTONES.md) for the **2,165+ solo commits** journey, and [**`CHANGELOG.md`**](./CHANGELOG.md) for engineering feature spotlights.

```mermaid
flowchart LR
  CLIENT["Bilingual EN/FA PWA · Telegram Bot · External MCP Clients"] --> CREATIVE["Cut Room NLE · Film Room · 60fps Logo Motion · Avatar · 4K"]
  CLIENT --> INTEL["380+ LLMs · Live Voice AI · Agents · Remote MCP (OAuth 2.1)"]
  CREATIVE --> QUEUE["Async Render Queue & Project Asset Graph"]
  INTEL --> ROUTER["Unified AI Gateway (72 Services · 470+ Models)"]
  QUEUE --> ROUTER
  ROUTER --> LEDGER["Atomic Credit Reserve / Settle / Auto-Refund"]
```

---

## Hard Engineering Problems Solved Solo

1. **Normalizing 470+ Heterogeneous AI Models Under One Interface:** Unified incompatible provider schemas (reasoning effort, multi-image/video/audio reference slots, aspect ratios, start/end video keyframes, SVG vector outputs, audio parameters, live token streaming) into a single deterministic UI with exact pre-flight credit pricing.
2. **Zero-Loss Atomic Credit Accounting:** Every generation reserves exact credits atomically before dispatch, settles only on verified asset delivery, and automatically refunds on upstream timeout or provider error — eliminating lost user funds across Web PWA, Remote MCP, and Telegram simultaneously.
3. **Browser-Native Post-Production Suite (Zero Desktop Installs):** Engineered a multi-track non-linear video editor (`Cut Room`), a live **60fps AI-coded Logo Motion studio**, a Film Room storyboarder, and 7 interactive 3D WebGL engineering labs directly in modular vanilla JavaScript without heavy framework bloat.
4. **True Bilingual (`EN / FA`) Darkroom PWA & OAuth 2.1 Remote MCP:** Built an editorial darkroom interface with strict RTL/LTR bidirectional isolation (`unicode-bidi`), Persian prompt auto-enhancement into studio-grade English photographic/cinematic instructions, and a domain-verified Streamable HTTP MCP server (`com.navidixstudio/navidix-studio`).

---

## Collaborations & Contact

Open to **AI Art & Film Direction (4K commercials, brand films, documentaries)**, **custom AI production pipelines for agencies & brands**, **AI-native product architecture**, and **global creative-tech partnerships**:

- **Live Platform:** [navidixstudio.com/en/](https://navidixstudio.com/en/) · **Studio:** [navidixstudio.com/studio.html](https://navidixstudio.com/studio.html) · **MCP Hub:** [navidixstudio.com/en/mcp.html](https://navidixstudio.com/en/mcp.html) · **About:** [navidixstudio.com/en/about.html](https://navidixstudio.com/en/about.html)
- **Official MCP Registry:** [com.navidixstudio/navidix-studio](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.navidixstudio) · **Glama:** [Verified Connector](https://glama.ai/mcp/connectors/com.navidixstudio.api/navidix-studio) · **Hugging Face:** [huggingface.co/NavidixStudio](https://huggingface.co/NavidixStudio)
- **Email:** [mohammadnavidi1380@gmail.com](mailto:mohammadnavidi1380@gmail.com) · **Direct Telegram:** [@NavidixStudio](https://t.me/NavidixStudio)
- **X (Twitter):** [@Navidixx](https://x.com/Navidixx) · **LinkedIn:** [Mohammad Navidi](https://www.linkedin.com/in/mohammad-navidi-7b8b75381)
- **YouTube:** [@navidix](https://youtube.com/@navidix) · **Telegram:** [@NavidixMedia](https://t.me/NavidixMedia) · **Bot:** [@navidix_bot](https://t.me/navidix_bot)

---

<div dir="rtl" align="right">

## معرفی فارسی — ویترین مهندسی و سرور رسمی MCP استودیو نویدیکس

**استودیو نویدیکس** ([`navidixstudio.com`](https://navidixstudio.com)) یک اکوسیستم و سیستم‌عامل کامل هوش مصنوعی چندرسانه‌ای است که به‌صورت **۱۰۰٪ تکی** توسط **محمد نویدی** طراحی و مستقر شده است:

- **ثبت رسمی در رجیستری جهانی MCP و فهرست‌های بین‌المللی:** سرور ریموت **`com.navidixstudio/navidix-studio`** (`https://api.navidixstudio.com/v1/mcp`) با احراز هویت `OAuth 2.1 + PKCE`، تاییدشده روی **Glama MCP Directory** و مرج‌شده در **`TensorBlock/awesome-mcp-servers`** برای اتصال مستقیم به Claude، Cursor، VS Code و ChatGPT.
- **۱۲+ موتور تخصصی تولید محتوا در مرورگر:** تدوینگر چندلایه‌ی ویدیو (**Cut Room NLE**)، **اتاق فیلم (Film Room)**، **استودیو لوگوموشن ۶۰ فریم و وکتور SVG**، **آواتار سخنگو**، **آپ‌اسکیل 4K**، **۵۷۸ سبک بصری و نورپردازی**، **استودیو صدا و موسیقی** (`Lyria 3 Pro`، `ElevenLabs v4`، گویندگی فارسی)، **گفت‌وگو با ۳۸۰+ مدل متنی** (`GPT-6.3 Astra`، `Claude Fable 5.2`، `Gemini 4 Neon & Carbon`، `GLM 5.4`)، **۷ آزمایشگاه تعاملی سه‌بعدی WebGL** و **ایجنت‌های خودمختار**.
- **زیرساخت تجاری و دفترکل اتمی (۷۲ سرویس بک‌اند و بیش از ۲٬۱۶۵ کامیت):** مسیریابی هوشمند بیش از ۴۷۰ مدل، صف رندر موازی، رزرو اتمی کردیت با بازگشت خودکار وجه در خطاها و ربات همگام تلگرام (`@navidix_bot`).

</div>
