<div align="center">

# Navidix Studio — A 470+ Model Multimodal AI Operating System Built 100% Solo

**Architecture Showcase, Engineering Case Study & Interactive Product Tour**

[![Live Platform](https://img.shields.io/badge/Live_Platform-navidixstudio.com-E31B23?style=for-the-badge)](https://navidixstudio.com)
[![AI Studio](https://img.shields.io/badge/AI_Studio-470%2B_Models-2B6CFF?style=for-the-badge)](https://navidixstudio.com/studio.html)
[![3D WebGL Labs](https://img.shields.io/badge/3D_WebGL_Labs-7_Live_Labs-10B981?style=for-the-badge)](https://navidixstudio.com/explore/)
[![Solo Commits](https://img.shields.io/badge/Solo_Commits-1%2C880%2B-D8A458?style=for-the-badge)](https://github.com/NavidixStudio)

*Built completely solo by [**Mohammad Navidi**](https://github.com/NavidixStudio) — AI-Native Full-Stack Systems Builder & Creative Technologist.*

</div>

---

## Why This Repository Exists

**Navidix Studio** ([`navidixstudio.com`](https://navidixstudio.com)) is a live, commercial, full-stack multimodal AI platform serving real users in both **English and Persian (`EN / FA`)**. Because the core production backend (billing ledger, authentication, provider orchestration) is proprietary, this public repository documents the **complete product scope, high-level system architecture, and hard engineering decisions** behind building and operating a 470+ model AI studio completely solo.

> For runnable open-source code from the platform, see our standalone MIT-licensed 3D WebGL labs:
> - [**`inside-a-3nm-cpu`**](https://github.com/NavidixStudio/inside-a-3nm-cpu) — Multi-scale 3nm CPU simulator with real 4-bit silicon adder, 3nm GAA transistor & live 48×48 2D Heat PDE FLIR camera
> - [**`geometry-of-meaning`**](https://github.com/NavidixStudio/geometry-of-meaning) — Interactive 3D LLM internals lab (8D word embeddings, vector algebra, Self-Attention rays & Softmax hallucination simulator)

---

## Live Product Visual Tour

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://navidixstudio.com/studio.html"><img src="./assets/studio-workspace.png" alt="Navidix AI Studio 4K Workspace" /></a>
      <br/><b><a href="https://navidixstudio.com/studio.html">Unified 4K Multimodal AI Studio</a></b>
      <br/><sub>9 specialized workbenches · 470+ frontier models · bilingual EN/FA PWA</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://navidixstudio.com/explore/inside-a-cpu/"><img src="./assets/lab-3nm-cpu-package.png" alt="Inside a 3nm CPU 3D Package" /></a>
      <br/><b><a href="https://navidixstudio.com/explore/inside-a-cpu/">Interactive 3D Hardware Lab (3nm CPU)</a></b>
      <br/><sub>100% procedural PBR Three.js · zero external 3D models</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://navidixstudio.com/explore/inside-a-cpu/?c=thermal"><img src="./assets/lab-3nm-cpu-flir.png" alt="Live FLIR Thermal PDE" /></a>
      <br/><b><a href="https://navidixstudio.com/explore/inside-a-cpu/?c=thermal">Real-Time 2D Heat PDE &amp; FLIR Camera</a></b>
      <br/><sub>Live CMOS power physics &amp; 100°C PROCHOT throttling</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://navidixstudio.com/explore/geometry-of-meaning/"><img src="./assets/lab-geometry-meaning.png" alt="Geometry of Meaning 3D Attention" /></a>
      <br/><b><a href="https://navidixstudio.com/explore/geometry-of-meaning/">3D Self-Attention &amp; Embeddings Observatory</a></b>
      <br/><sub>Live multi-layer attention beams &amp; Softmax temperature sampler</sub>
    </td>
  </tr>
</table>

---

## Complete Feature Matrix — 9 Production Workbenches Built Solo

| Workbench | Key Capabilities Engineered | Flagship Models Supported (Nov 2026) |
| :--- | :--- | :--- |
| **1. Multi-Model Chat & Reasoning** | Unified switching across 380+ LLMs, live web search with clickable source citations, pinned conversations, vertical message minimap scroll-rail, multimodal vision/document inputs, code highlighting | `Claude Fable 5.2`, `Claude Opus/Sonnet 5.5`, `GPT-6.2 Astra`, `GPT-6.2 Sol`, `Gemini 4 Neon`, `Gemini 4 Carbon`, `DeepSeek V4.1`, `Qwen4 Max`, `Grok 4.7` |
| **2. Live Voice Assistant** | Low-latency interactive voice mode integrated directly in the studio sidebar | Real-time speech + frontier LLM orchestration |
| **3. Cinema, Image & Video Suite** | Structured project workspace (`Characters`, `Shots`, `Visual Styles` folders), **Film Room**, **AI Video Editor**, **Talking Avatar Studio**, **4K AI Upscaler**, **Logo Motion Studio**, automatic bilingual prompt enhancer, multi-reference face-lock, start/end frame control & subtitle generation | `Flux 3 Image & Video`, `Gemini Nano Banana 2.1`, `GPT Image 2.6`, `Riverflow v2.6`, `Recraft V4.1 Pro Vector (SVG)`, `Gemini Omni 1.2 Flash`, `Seedance 2.0`, `Google Veo 3.1`, `Kling v3.0 / O1` |
| **4. Audio, Persian TTS & Music** | Studio-grade Persian text-to-speech, voice cloning pipelines, cinematic SFX/Foley & AI music synthesis | `Navidix Persian TTS`, Voice Cloning & SFX engines |
| **5. Live Code & Website Builder** | Interactive code & site generation workbench with starter templates and live rendering | `Gemini 4 Neon`, `Claude Fable 5.2`, `GPT-6.2 Astra` |
| **6. Autonomous AI Agents** | Multi-step agentic workflows for automated research, analysis & production tasks | Frontier reasoning + tool-use orchestration |
| **7. Unified AI Gateway & Atomic Ledger** | Automated multi-provider routing, live model catalog sync, health probing, dynamic pricing, **atomic credit reservation & auto-refund on failed generations**, 30-day subscriptions + permanent non-expiring credits, local Shetab/ZarinPal + Crypto payments | 66 modular backend services |
| **8. Synchronized Telegram Bot** | Native mobile studio inside Telegram ([`@navidix_bot`](https://t.me/navidix_bot)) sharing the exact same user wallet and asset history | Synced with core gateway |
| **9. Interactive 3D Science & Knowledge** | **7 zero-build Three.js WebGL interactive science labs** ([`/explore/`](https://navidixstudio.com/explore/)), **400+ tested prompts**, **27 art-history visual styles timeline**, deep 2026 AI benchmarks & science documentaries | Pure procedural Three.js PBR + editorial SEO |

---

## High-Level System Architecture

See [**`ARCHITECTURE.md`**](./ARCHITECTURE.md) for the full systems design notes (atomic credit accounting, multi-provider normalization, bilingual RTL/LTR PWA architecture, and zero-build WebGL engineering).

```mermaid
flowchart LR
  CLIENT["Bilingual Web PWA & Telegram Bot"] --> UI["9 Creative Workbenches"]
  CLIENT --> WEBGL["7 Zero-Build 3D WebGL Labs"]
  UI --> ROUTER["Unified AI Gateway - 470+ Models"]
  ROUTER --> HEALTH["Health Probes & Live Catalog Sync"]
  ROUTER --> LEDGER["Atomic Credit Reserve / Settle / Auto-Refund"]
  ROUTER --> TEXT["LLM & Coding Providers"]
  ROUTER --> MEDIA["4K Image, SVG & Cinema Video Providers"]
  ROUTER --> AUDIO["Persian TTS, Lip-Sync & Music Providers"]
```

---

## Hard Engineering Problems Solved Solo

1. **Normalizing 470+ Heterogeneous AI Models Under One Interface:** Unified disparate provider schemas (reasoning effort levels, multi-image reference slots, aspect ratios, start/end video keyframes, pure SVG vector outputs, streaming deltas) into a clean capability-driven studio UI.
2. **Zero-Loss Atomic Credit Accounting:** Every generation reserves exact credits atomically before dispatch, settles on verified asset delivery, and automatically refunds on upstream timeout or provider error — eliminating double-charges or lost user funds.
3. **True Bilingual (`EN / FA`) Darkroom PWA:** Built an editorial darkroom interface with proper RTL/LTR bidirectional isolation (`unicode-bidi`), custom tabular numeral typography, installable offline-aware PWA behavior, and fast zero-framework-bloat initial loads.
4. **Procedural Zero-Asset 3D Scientific Visualization:** Built 7 interactive 3D WebGL simulations with zero external `.glb`/texture downloads — generating PBR brushed metals, photolithography silicon dies, and live 2D finite-difference PDE thermal maps directly in the browser.

---

## Connect & Collaborate

Built solo with relentless focus on craft, velocity, and shipping real systems. Open to **global collaborations, creative-tech roles, AI product advisory, and strategic partnerships**:

- **Live Platform:** [navidixstudio.com](https://navidixstudio.com)
- **Email:** [mohammadnavidi1380@gmail.com](mailto:mohammadnavidi1380@gmail.com)
- **X (Twitter):** [@Navidixx](https://x.com/Navidixx)
- **LinkedIn:** [Mohammad Navidi](https://www.linkedin.com/in/mohammad-navidi-7b8b75381)
- **YouTube:** [@navidix](https://youtube.com/@navidix) · **Telegram:** [@NavidixMedia](https://t.me/NavidixMedia)

---

<div dir="rtl" align="right">

## معرفی فارسی — معماری و کیس‌استادی استودیو نویدیکس

**استودیو نویدیکس** ([`navidixstudio.com`](https://navidixstudio.com)) یک سیستم‌عامل کامل هوش مصنوعی چندرسانه‌ای است که به‌صورت **۱۰۰٪ تکی** توسط **محمد نویدی** طراحی، مهندسی و روی سرور زنده مستقر شده است. این مخزن عمومی بدون افشای کدهای خصوصی بک‌اند، معماری کلان، تصمیمات مهندسی و دامنه‌ی واقعی سیستم را مستند می‌کند:

- **۴۷۰+ مدل فعال در ۹ میزکار یکپارچه:** دستیار صوتی زنده، گفت‌وگو و استدلال عمیق، استودیوی کامل تصویر و ویدیوی 4K (اتاق فیلم، تدوین، آواتار سخنگو، آپ‌اسکیل 4K، لوگوموشن، مدیریت پروژه/شخصیت/شات)، صدا و گویندگی فارسی، کد و سایت‌ساز، ایجنت‌های خودمختار و ربات همگام تلگرام (`@navidix_bot`).
- **دفترکل اتمی کردیت و مسیریابی هوشمند:** رزرو اتمی اعتبار پیش از ارسال درخواست، بازگشت خودکار وجه در صورت خطای سرویس‌دهنده، پایش سلامت مدل‌ها و قیمت‌گذاری پویا در ۶۶ سرویس بک‌اند.
- **پلتفرم علمی تعاملی سه‌بعدی:** ۷ آزمایشگاه زنده‌ی WebGL/Three.js بدون فایل سه‌بعدی خارجی ([`navidixstudio.com/explore/`](https://navidixstudio.com/explore/)) که نسخه‌های متن‌باز دو تجربه‌ی پرچم‌دار آن در ریپوهای [`inside-a-3nm-cpu`](https://github.com/NavidixStudio/inside-a-3nm-cpu) و [`geometry-of-meaning`](https://github.com/NavidixStudio/geometry-of-meaning) منتشر شده‌اند.

</div>
