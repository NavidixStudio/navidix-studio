# Engineering Spotlight #02 — OAuth 2.1 Remote MCP Server, Atomic Ledger & Dec 2026 Flagship Wave

> **Product:** [Navidix Studio MCP Hub](https://navidixstudio.com/en/mcp.html) · **Release:** `v2026.12` · **Author:** [Mohammad Navidi](https://github.com/NavidixStudio)

<p align="center">
  <img src="../assets/product-hunt/05_remote_mcp_oauth21.png" width="94%" alt="Navidix Studio OAuth 2.1 Remote MCP Server" />
</p>

---

## The Problem: Agents Can Write Code, But Struggle With Multi-Model Media & Billing Safety

When developers connect AI agents (Claude Code, Cursor, VS Code, ChatGPT) to external creative APIs, two things usually break:
1. **Manual API Key Sprawl:** Users are forced to copy/paste static secrets across `.env` and IDE JSON configs for every separate image, video, audio, and LLM vendor.
2. **Unprotected Upstream Spend:** Long-running 4K video and multi-reference image jobs frequently time out or fail upstream — leaving users paying for failed renders or debugging half-finished state.

---

## How We Engineered It (`com.navidixstudio/navidix-studio`)

1. **Zero-Secret OAuth 2.1 + PKCE Streamable HTTP Transport:**
   - Implemented `RFC 7591` Dynamic Client Registration and `RFC 9728` Protected Resource Metadata at `https://api.navidixstudio.com/v1/mcp`.
   - Verified domain ownership via HTTP Ed25519 proof (`https://navidixstudio.com/.well-known/mcp-registry-auth`) on the **Official MCP Registry**, verified as healthy across **24 live tools** on [Glama](https://glama.ai/mcp/connectors/com.navidixstudio.api/navidix-studio), and merged into [`TensorBlock/awesome-mcp-servers`](https://github.com/TensorBlock/awesome-mcp-servers).
2. **Shared Atomic Credit Ledger (`reserve → settle → auto-refund`):**
   - Whether a request comes from the Web PWA, the Telegram bot (`@navidix_bot`), or an external MCP IDE client, it hits the exact same **72-service backend ledger**.
   - Exact credits are reserved atomically before provider dispatch, settled only after verified media output, and automatically refunded on any upstream error.
3. **December 2026 Flagship Wave Normalized Day-One:**
   - Unified new multi-reference schemas across **`GPT-6.3 Astra`** (1.05M context + native PDF/vision), **`FLUX 3.1 Video & Image`** (multi-reference video + 4K upscale), **`Gemini Nano Banana 3`** (4K + transparent PNG + crisp Persian/Latin typography), **`HappyWan Prime`** (2–45s continuous shots with native audio), **`Seedance 2.5`**, **`GLM 5.4`**, **`MiniMax M4`**, and **`Recraft V2`** — alongside growing our visual taxonomy to **578 curated visual styles** across **2,165+ solo commits**.

---

<div dir="rtl" align="right">

## خلاصه‌ی فارسی — سرور ریموت MCP با OAuth 2.1، دفترکل اتمی و موج مدل‌های دسامبر ۲۰۲۶

به‌جای اینکه توسعه‌دهنده مجبور باشد ده‌ها کلید API مختلف را توی Claude Code یا Cursor کپی کند، سرور ریموت **`com.navidixstudio/navidix-studio`** را با احراز هویت امن **`OAuth 2.1 + PKCE`** ساختیم و روی رجیستری رسمی MCP، دایرکتوری Glama (۲۴ ابزار فعال) و `TensorBlock/awesome-mcp-servers` ثبت کردیم. تمام درخواست‌های وب، ربات تلگرام و MCP از یک **دفترکل اتمی کردیت** (با بازگشت خودکار وجه در خطاهای بالادستی) عبور می‌کنند و موج جدید مدل‌های دسامبر ۲۰۲۶ (`GPT-6.3 Astra`، `FLUX 3.1 Video & Image`، `Gemini Nano Banana 3`، `HappyWan Prime`، `Seedance 2.5` و `GLM 5.4`) به‌صورت یکپارچه در دسترس هستند.

</div>
