# Navidix Studio — High-Level Systems Architecture Notes

> **Security Note:** This document describes high-level architectural patterns and engineering trade-offs only. All proprietary code, internal routes, credentials, and operational infrastructure remain private.

## 1. Unified Multi-Provider AI Gateway (66 Services · 470+ Models)

Modern frontier AI capabilities are fragmented across dozens of model families and incompatible APIs (chat streaming, extended reasoning budgets, multi-image reference editing, editable SVG generation, start/end-frame video synthesis, lip-synced audio, music, and TTS).

Navidix Studio solves this through a **capability-normalized routing layer**:
- **Live Catalog Synchronization:** Continuously syncs active model metadata, context windows, and cost schedules while surfacing curated flagship shelves for daily creative workflows.
- **Capability Matrix Normalization:** Maps model-specific constraints (max reference images, supported aspect ratios, clip durations, native audio support, vector output) into deterministic frontend controls so users never hit silent parameter mismatches.
- **Automated Health Probing & Async Render Queue:** Proactively monitors upstream provider responsiveness and queues long-running 4K video/audio jobs in parallel so creators can keep working across other rooms uninterrupted.

## 2. Atomic Credit Ledger & Fault-Tolerant Billing

Running pay-per-use multimodal AI generation (especially 4K video, audio synthesis, and frontier reasoning models) requires strict financial correctness:
- **Reserve → Execute → Settle / Auto-Refund:** Before dispatching an upstream job, the ledger atomically reserves the estimated credit cost. Upon verified delivery, actual usage is settled; if an upstream provider fails or times out, reserved credits are automatically refunded.
- **Dual-Track Wallet Priority:** Supports both monthly plans and permanent non-expiring top-up credits, automatically burning expiring quota before permanent balance.
- **Multi-Channel Real-Time Sync:** The Web PWA and the Telegram Studio Bot (`@navidix_bot`) operate against the exact same unified wallet and generation history.

## 3. Browser-Native Post-Production & Cinema Engines

Rather than dumping outputs into a flat chat log, the Studio ships dedicated browser-native production modules:
- **Multi-Track NLE Video Editor (`Cut Room`):** Non-linear timeline editing directly in the browser — sequence generated shots, trim clips, layer narration/music/SFX tracks, apply transitions & subtitles, and export final video without desktop software.
- **Film Room & Project Asset Graph:** Organizes work into **Projects → Characters / Shots / Visual Styles** so directors preserve character continuity and aesthetic consistency across multi-shot films.
- **60fps Code Logo Motion & SVG Studio:** Combines pure vector SVG generation with an AI-directed 60fps procedural animation engine (`Gemini 4 Neon` / `Claude 5`), audio-reactive voiceover sync, 1080p/2K export, and 1-click handoff to Cut Room.
- **Talking Avatar, 4K Upscaler & Full-Res Lightbox Viewer:** One-click creative pipelines sending any generated image straight into motion, lip-sync, 4K restoration, or timeline editing.

## 4. Autonomous Agents, Live Voice AI & Bilingual PWA (`EN / FA`)

- **Persistent Agent Workspaces & Code/Site Builder:** Multi-step autonomous workspaces that research, write, generate media, build live code previews, and store assets inside user projects, with external publishing Connectors.
- **Live Voice AI & 398-Style Visual Engine:** Real-time conversational voice mode with live web search, keyboard-first `Cmd+K` command palette, and bilingual prompt intelligence that expands natural Persian ideas into studio-grade English photographic/cinematic prompts while keeping Persian typography intact *(alongside a side collection of interactive educational demos at [`/explore/`](https://navidixstudio.com/explore/))*.
