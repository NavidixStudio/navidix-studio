# Navidix Studio — High-Level Systems Architecture Notes

> **Security Note:** This document describes high-level architectural patterns and engineering trade-offs only. All proprietary code, internal routes, credentials, and operational infrastructure remain private.

## 1. Unified Multi-Provider AI Gateway (470+ Models)

Modern frontier AI capabilities are fragmented across dozens of model families and incompatible APIs (chat streaming, extended reasoning budgets, multi-image reference editing, editable SVG generation, start/end-frame video synthesis, lip-synced audio, and TTS).

Navidix Studio solves this through a **capability-normalized routing layer**:
- **Live Catalog Synchronization:** Continuously syncs active model metadata, context windows, and cost schedules while surfacing curated flagship shelves for daily creative workflows.
- **Capability Matrix Normalization:** Maps model-specific constraints (e.g., max reference images, supported aspect ratios, duration limits, native audio support, vector output) into deterministic frontend controls so users never encounter silent parameter mismatches.
- **Automated Health Probing:** Proactively monitors upstream provider responsiveness to preserve reliability under heavy traffic.

## 2. Atomic Credit Ledger & Fault-Tolerant Billing

Running pay-per-use multimodal AI generation (especially 4K video and frontier reasoning models) requires strict financial correctness:
- **Reserve → Execute → Settle / Auto-Refund:** Before dispatching an upstream job, the ledger atomically reserves the estimated credit cost. Upon verified completion, actual usage is settled; if an upstream provider fails or times out, reserved credits are automatically refunded.
- **Dual-Track Wallet Priority:** Supports both 30-day monthly subscriptions and permanent non-expiring top-up credits, automatically spending expiring subscription credits before permanent balance.
- **Multi-Channel Sync:** The Web PWA and the Telegram Studio Bot (`@navidix_bot`) operate against the same unified wallet and generation history.

## 3. Creative Production Workspace Architecture (9 Workbenches)

Rather than dumping outputs into an unorganized chat log, the Studio provides structured production tooling:
- **Project Hierarchy:** Users organize assets into **Projects → Characters / Shots / Visual Styles** folders, enabling consistent multi-shot cinema workflows.
- **Specialized Micro-Studios:** Dedicated interfaces for **Film Room**, **Video Editor**, **Talking Avatar**, **4K Upscaler**, **Logo Motion**, **Audio/Persian TTS**, **Code & Site Builder**, and **Autonomous Agents**.
- **Bilingual Prompt Intelligence:** Allows creators to write natural Persian ideas and automatically expand them into studio-grade English photographic/cinematic prompts while keeping Persian typography intact where needed.

## 4. Zero-Build Procedural 3D WebGL Engine (`/explore/`)

The Interactive Science Platform delivers 7 real-time 3D educational laboratories directly inside the browser with **zero build pipelines and zero external `.glb` 3D assets**:
- **Procedural PBR Materials:** Brushed metallic finishes, fiberglass PCBs, photolithographic silicon dies, and etched logic macros are synthesized on offscreen HTML5 canvases with dedicated color + bump maps and `PMREMGenerator` studio reflections.
- **Real Client-Side Numerical Solvers:**
  - *Inside a 3nm CPU:* Live 4-bit Boolean ripple-carry circuit evaluation, quantum-tunneling threshold physics, and a real-time `48×48` 2D finite-difference Heat PDE solver mapped to an authentic Ironbow FLIR spectrum with automatic 100°C `PROCHOT` throttling.
  - *The Geometry of Meaning:* Live 8D unit-normalized embeddings, cosine similarity, vector algebra, scaled dot-product Self-Attention across 12 layers, Softmax Temperature + Top-P sampling, Shannon entropy, perplexity, and orthogonal `SO(8)` basis rotations.
