<div align="center">

# ⚡ GAISTUDIOPROXY — Google AI Studio Proxy

### **Turn Your Authenticated Google AI Studio Playground Session Into a Hardened, Loopback-Only OpenAI Agentic API — With 1-Click 8-Step Workflow Automation, Self-Healing Cross-Laptop Storage, and Strict `$0` CDP-Only Billing Isolation.**

[![Download v1.4.1](https://img.shields.io/badge/Download-v1.4.1_(Win64_%7C_macOS_arm64)-1f6feb?style=for-the-badge)](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.4.1)
[![Platform](https://img.shields.io/badge/Platform-Windows_x64_%7C_macOS_arm64-0078D6?style=for-the-badge)](#-download--installation)
[![Built With](https://img.shields.io/badge/Built_With-Rust_%2B_Tauri_v2-DEA584?style=for-the-badge&logo=rust)](#-architecture--security-boundaries)
[![Bind](https://img.shields.io/badge/Bind-127.0.0.1:8001_Loopback_Only-16A34A?style=for-the-badge)](#-security-opsec--privacy-guarantees)
[![Billing Guard](https://img.shields.io/badge/Billing_Guard-%240_CDP--Only_Default-16A34A?style=for-the-badge)](#-what-is-gaistudioproxy)
[![Workflow](https://img.shields.io/badge/Workflow-8--Step_Automation_%2B_Error_Logs-0891B2?style=for-the-badge)](#-whats-new-in-v141)
[![Catalog](https://img.shields.io/badge/Catalog-12_Verified_Models-8957e5?style=for-the-badge)](#-supported-model-catalog--thinking-matrix)

**GAISTUDIOPROXY = Google AI Studio Proxy** *(a local desktop bridge studio for AI coding agents & OpenAI SDK clients)* · **Native Rust + Tauri v2 Standalone Binaries · Standby-First Manual/Workflow Start · Strict `$0` CDP-Only Default · Zero SQLite Cookie Scraping · Zero Cloud Telemetry**

[⬇️ Download v1.4.1](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.4.1) · [What's New in v1.4.1](#-whats-new-in-v141) · [Capabilities](#-key-capabilities-at-a-glance) · [Model Matrix](#-supported-model-catalog--thinking-matrix) · [Studio Showcase](#-studio-showcase--workspace-views) · [SHA-256 Verification](#-verify-binary-integrity-sha-256)

</div>

---

## 🔥 What is GAISTUDIOPROXY?

**`GAISTUDIOPROXY`** (*Google AI Studio Proxy*) is a hardened, loopback-only desktop studio (`127.0.0.1:8001`) that bridges your own authenticated **Google AI Studio Playground** (`aistudio.google.com`) web session into a full **OpenAI-compatible Agentic API (`v1/chat/completions`, `v1/models`)**.

Built for **Block Goose Desktop**, **Goose Web**, **T3 Code**, Cursor, Cline, Continue, Open WebUI, and OpenAI SDK workflows, `GAISTUDIOPROXY` eliminates Python/Node runtime hassles, accidental API billing, and orphan Chrome processes inside a single **native Rust + Tauri v2 executable**:

- 🤖 **1-Click 8-Step Workflow Automation:** Orchestrate Profile & ACL verification → Chrome CDP Sign-In *(with Human-in-the-Loop pause/resume)* → Google AI Plan & Live Model Discovery → Empirical CDP Controls Self-Check → Loopback & `$0` Billing Guard → SSE + Tool Calling Readiness → Non-Clobbering Goose & T3 Cache Sync → Optional Agentic Harness Launch, complete with **per-step live status** and **isolated per-step Error Logs**.
- 🔒 **Strict `$0` CDP-Only Default + Paid API Billing Guard:** Routes every turn over Chrome DevTools Protocol (`TRANSPORT_MODE=cdp`) through your authenticated AI Studio Playground session. The official billed Gemini REST API (`http`) stays completely disabled unless you explicitly opt in via `allow_paid_http_api`.
- 🧭 **Plan-Aware Model Gating (`Free` / `Google AI Pro` / `Google AI Ultra`):** Automatically detects paid-locked models on the active Chrome profile, disables them in the UI, excludes them from `/v1/models` and Goose/T3 sync, and fails fast with HTTP `403` (`model_requires_paid_plan`) before touching AI Studio.
- 💻 **Cross-Laptop & macOS ARM64 Bulletproof Portability:** Self-healing SQLite `cache.db` (WAL → `DELETE` fallback on network/USB volumes, automatic schema migration, corrupt-file auto-recovery, temp-dir & `:memory:` fallbacks) plus writable data-directory probing so running from a read-only folder or mounted macOS `.dmg` never crashes.
- 🔌 **Loopback Port Isolation (`127.0.0.1:8001`):** Defaults to port `8001` on `127.0.0.1` only (`64 MiB` body limit for Vision payloads), running side-by-side cleanly with sibling local proxies on port `8000` (e.g., [GGSP](https://github.com/T77GHOIB/ggsp)) and multi-instance T3 Code installations.
- 🧹 **Win32 Job Object & Clean Child-Tree Exit:** Binds managed Chrome processes to an OS Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) on Windows or process-tree cleanup on macOS, terminating only its own spawned PID tree on **Exit App** *(never runs `taskkill /IM chrome.exe`)*.

---

## 🚀 What's New in `v1.4.1`

- **⏸️ Standby-First Startup (Manual Trigger & Workflow Start Only):**
  - Opening `GAISTUDIOPROXY` no longer auto-binds port `127.0.0.1:8001` or auto-launches headless Chrome CDP in the background.
  - The desktop app opens cleanly in **Standby Mode** (`Proxy Standby`) and only activates the loopback OpenAI proxy when you explicitly click **`Start Proxy`** (TopBar / Dashboard / API Gateway) or run **`1-Click Workflow Automation`** (Step `05` starts the loopback gateway automatically). Clicking **`Stop Proxy`** cleanly releases port `8001` and closes headless CDP without exiting the Studio app.
- **🧹 Automatic Anti-Stale WebView2 Cache Purge & Windows AppUserModelID:**
  - Deterministic compile-time FNV-1a UI fingerprint (`GAISTUDIO_UI_BUILD_ID`) paired with `.gaistudio_ui_build_stamp` automatically purges stale Edge WebView2 `EBWebView\Default\{Cache, Code Cache, GPUCache, Service Worker}` folders across `.exe` upgrades while strictly preserving `Local Storage`, `IndexedDB`, and operator preferences.
  - Registers explicit Windows AppUserModelID (`T77GHOIB.gaistudioproxy`) for crisp taskbar pinning and ships with graceful WebView2 Runtime diagnostics.
- **🎨 New Flagship 2K Squircle App Icon (`T77 GAIPROXY`):**
  - Updated high-resolution desktop icons across Windows `.exe` (`.ico`), macOS `.app` / `.dmg` (`.icns`), System Tray, and Pro-NOC Studio header/favicon.
- **⚡ 1-Click 8-Step Workflow Automation (`Workflow Automation`)**
  - **Live 8-Step Animated Graph** spanning Control Plane (`01` Chrome & Profile Check → `02` Chrome CDP & Sign-In → `03` Plan & Live Models → `04` Verify CDP Controls) and Data Plane / Harness (`05` Loopback & Billing Guard → `06` SSE & Tool Readiness → `07` Sync Goose & T3 Cache → `08` Launch Agentic Harness).
  - **Per-Step Status & Error Log Inspector:** Every single step (`01`–`08`) tracks its own status (`PENDING`, `RUNNING`, `SIGN-IN`, `COMPLETED`, `SKIPPED`, `ERROR`), duration, live detail, expandable **Diagnostic & Error Log** drawer, 1-click **Copy Error Log**, and 1-click **Filter Main Log** linkage.
  - **Pro-NOC `LiveLogViewer`:** Filter step events by severity (`ALL` / `INFO` / `WARN` / `ERROR`) or per-step stream chips, highlight search matches, toggle Live Tail, copy all lines, or export `.log` files — styled cleanly in both **Dark Mode** and **Light Mode**.
  - **Human-in-the-Loop Sign-In Pause/Resume:** Automatically opens Chrome and pauses at Step `02` if the profile needs Google Sign-In / 2FA, resuming the pipeline cleanly once authenticated.
- **🛡️ Cross-Laptop Self-Healing `cache.db`, Portable Data Paths & Native macOS ARM64 Parity**
  - Unified canonical SQLite schema with automatic non-destructive migration, `PRAGMA busy_timeout = 5000`, `PRAGMA quick_check(1)` + write round-trip verification, WAL-to-`DELETE` fallback, corrupt-file auto-recreate, and automatic OS temp-dir / `:memory:` fallbacks.
  - Automatic read-only install directory detection (`is_dir_writable` probe) falling back cleanly to `%LOCALAPPDATA%\gaistudioproxy` (Windows) or `~/Library/Application Support/gaistudioproxy` (macOS), plus stale copied `.env` path recovery.
  - Native macOS ARM64 POSIX `0700` ACL hardening, Finder folder picker (`osascript`), Chrome window focus for 2FA Sign-In, macOS Chrome/Edge/Brave/sibling profile discovery, Goose/T3 `.app` detection, **Google AI Studio Chat History Manager (`/library`)**, **Empirical CDP Controls Self-Check**, **Dependency Doctor**, and **Non-Clobbering Goose & Multi-Instance T3 Code Sync**.

---

## ⬇️ Download & Installation

**System Requirements:** Windows 10/11 (64-bit) with Chrome or Edge **or** macOS 11+ Apple Silicon (`arm64` / M1–M4) with Google Chrome, Microsoft Edge, Brave, or Chromium installed. Zero Python, Node.js, or Rust runtime dependencies required.

### Windows 10 / 11 (`x64`)
1. Download **`gaistudioproxy.exe`** from [**GitHub Releases → `v1.4.1`**](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.4.1) and place it in any folder.
2. *(Recommended)* Verify the SHA-256 digest below before launching.
3. Launch **`gaistudioproxy.exe`** *(opens cleanly in Standby Mode without auto-starting Chrome or port `8001`)*, open **Workflow Automation** → click **Start 1-Click Workflow** (or click **Start Proxy** in the top bar), complete your one-time Google AI Studio login inside an isolated profile, and connect Goose, T3 Code, or any OpenAI client to `http://127.0.0.1:8001/v1`.

### macOS Apple Silicon (`arm64` — M1 / M2 / M3 / M4)
1. Download **`gaistudioproxy_1.4.1_macos-arm64.dmg`** from [**GitHub Releases → `v1.4.1`**](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.4.1), open it, and drag **`gaistudioproxy.app`** into **`Applications`**.
2. Clear the macOS quarantine attribute once in Terminal before first launch *(required for unsigned community builds)*:
   ```bash
   xattr -cr /Applications/gaistudioproxy.app
   ```
3. Launch **`gaistudioproxy.app`** (persistent data & `cache.db` are stored cleanly in `~/Library/Application Support/gaistudioproxy`), click **Start Proxy** or run **Workflow Automation**, and connect Goose / T3 Code / OpenAI clients to `http://127.0.0.1:8001/v1`.

### 🔒 Verify Binary Integrity (SHA-256)

| Release | Platform | File | Size | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **`v1.4.1`** *(Latest)* | **Windows 10/11 (`x64`)** | [`gaistudioproxy.exe`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.4.1/gaistudioproxy.exe) | `26,055,168` bytes (`24.85 MiB`) | `8f18d2d52d2e188af81394c07b7205bcc2f4dacc6b08e5987ff52c536666352a` |
| **`v1.4.1`** *(Latest)* | **macOS Apple Silicon (`arm64`)** | [`gaistudioproxy_1.4.1_macos-arm64.dmg`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.4.1/gaistudioproxy_1.4.1_macos-arm64.dmg) | `15,412,233` bytes (`14.70 MiB`) | `6462e33888138ed628cd61bd313afe6b6326cc8b15bab821014c3b61ac87e929` |
| **`v1.4.1`** | **Checksums** | [`SHA256SUMS.txt`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.4.1/SHA256SUMS.txt) | `188` bytes | — |

Verify locally before running:

```powershell
# Windows (PowerShell)
(Get-FileHash .\gaistudioproxy.exe -Algorithm SHA256).Hash.ToLower()
```

```bash
# macOS (Terminal)
shasum -a 256 gaistudioproxy_1.4.1_macos-arm64.dmg
```

> [!NOTE]
> Both `v1.4.1` binaries were compiled natively with pure-Rust TLS (`rustls-tls`) and static CRT (`0` VC++ Redistributable DLLs) after passing full frontend unit tests (`vitest` `9/9`), `cargo clippy --all-targets -- -D warnings` (`0` warnings on Windows x64 & macOS `aarch64-apple-darwin`), `cargo test` (`17/17` passing), and headless `--smoke-test` (`EXIT=0`). Always confirm your local digest matches [`SHA256SUMS.txt`](SHA256SUMS.txt).

---

## ✨ Key Capabilities at a Glance

| Module | What It Does | Highlights |
| :--- | :--- | :--- |
| **📊 Studio Dashboard** | Live Pro-NOC telemetry, quota meters & harness hub | Tracks **Session Ready**, **CDP Transport / `$0` Billing Guard**, **Requests & `<5 ms` Local Titles**, **TTFT / TPS throughput**, active **Google AI Plan tier**, persistent **5-hour / Daily (`00:00 PT`) / 7-day** meters, and 1-click Goose / T3 Code controls |
| **⚡ Workflow Automation** | 1-click 8-step automated setup & verification pipeline | Animated 8-node graph, **Per-Step Status & Error Log Inspector** (`01`–`08`), Human-in-the-Loop Sign-In pause/resume, Paid Model Gate fail-fast/auto-fallback, and searchable `LiveLogViewer` with `.log` export |
| **👤 Chrome CDP & Profiles** | Multi-profile Google AI Studio session manager | Per-profile ACL-protected `chrome_profiles/<name>` isolation (Windows NTFS `icacls` & macOS POSIX `chmod 0700`), Cross-Tool Profile Discovery, safe lock-skipping Clone/Import, and interactive Chrome OAuth sign-in |
| **⚙️ Model & Run Settings** | Real-time AI Studio Playground & Plan-Gate controls | Presets (`Coding`, `Research`), **Plan-Aware Model Gating** (`Free` / `Pro` / `Ultra`), interactive Exposed Models table, `thinking_level` / `thinking_budget` clamping, `4×5` Run Safety Settings, **Search / URL Context / Code Execution / Maps**, and `Native System Instructions` |
| **🗂️ AI Studio History** | Out-of-band Google AI Studio `/library` manager | Lists, searches, opens, and selectively deletes saved Playground chat prompts in a temporary isolated CDP tab without disturbing the active `/prompts/new_chat` proxy session |
| **🔌 OpenAI Proxy & Harness** | Local OpenAI gateway, readiness tester & playground | Loopback `http://127.0.0.1:8001/v1` (`64 MiB` Vision limit), `<tool_call>` parsing + JSON repair, `<5 ms` local title replies, **1-Click Harness Readiness Test** (SSE + Tool Calling), Built-in Live Chat Playground, and **Non-Clobbering Goose & T3 Code** sync |
| **🩺 Dependency Doctor & `cache.db`** | Cross-laptop environment & cache self-check | Audits Chromium binaries, writable data dirs, profile ACLs, loopback port isolation, Goose/T3 installs, and self-healing SQLite `cache.db` (Prune & Vacuum / Clear Cache) |
| **📜 Logs & Telemetry** | Live redacted runtime log & request telemetry stream | Filters redacted events across `INIT`, `REQUEST`, `CDP`, `TOOL`, `VISION`, `GUARDRAIL`, `FIREWALL`, `WORKFLOW`, `ERROR` with automatic secret masking (`<REDACTED:len=N>`) and `proxy_lastrun.log` rotation |

---

## 🧠 Supported Model Catalog & Thinking Matrix

All `12` catalog models expose **`1,000,000` token context windows** and **Vision image support** (`64 MiB` request body limit). Paid-locked models are automatically gated according to your authenticated account's live Google AI Plan (`Free` vs `Google AI Pro` vs `Google AI Ultra`):

| Model ID | Display Name | Family | Thinking Parameter | Allowed Levels / Budget Range | Default | Max Output | Maps Grounding | Temp / Top P Control |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `gemini-4-neon` | Gemini 4 Neon | `gemini-4` | `thinking_level` | `low`, `medium`, `high`, `xhigh` | `high` | `1,048,576` | — | Model-locked |
| `gemini-4-hydrogen` | Gemini 4 Hydrogen | `gemini-4` | `thinking_level` | `low`, `medium`, `high`, `xhigh` | `high` | `1,048,576` | — | Model-locked |
| `gemini-4-carbon` | Gemini 4 Carbon | `gemini-4` | `thinking_level` | `low`, `medium`, `high` | `medium` | `1,048,576` | — | Model-locked |
| `gemini-4-argon` | Gemini 4 Argon | `gemini-4` | `thinking_level` | `low`, `medium`, `high` | `medium` | `1,048,576` | — | Model-locked |
| `gemini-3.8-flash` | Gemini 3.8 Flash | `gemini-3` | `thinking_level` | `low`, `medium`, `high` | `medium` | `65,536` | Supported | Model-locked |
| `gemini-3.5-flash-lite` | Gemini 3.5 Flash Lite | `gemini-3` | `thinking_level` | `minimal`, `low`, `medium`, `high` | `minimal` | `65,536` | Supported | Model-locked |
| `gemini-3.1-pro-preview` | Gemini 3.1 Pro Preview | `gemini-3` | `thinking_level` | `low`, `medium`, `high` | `high` | `65,536` | Supported | Configurable |
| `gemini-3.1-flash-lite` | Gemini 3.1 Flash Lite | `gemini-3` | `thinking_level` | `minimal`, `low`, `medium`, `high` | `minimal` | `65,536` | Supported | Model-locked |
| `gemini-3-flash-preview` | Gemini 3 Flash Preview | `gemini-3` | `thinking_level` | `minimal`, `low`, `medium`, `high` | `medium` | `65,536` | Supported | Configurable |
| `gemini-2.5-pro` | Gemini 2.5 Pro | `gemini-2.5` | `thinking_budget` | `128 – 32,768` | `8,192` | `65,536` | — | Configurable |
| `gemini-2.5-flash` | Gemini 2.5 Flash | `gemini-2.5` | `thinking_budget` | `0 – 24,576` | `4,096` | `65,536` | — | Configurable |
| `gemini-2.5-flash-lite` | Gemini 2.5 Flash-Lite | `gemini-2.5` | `thinking_budget` | `0 – 24,576` | `0` | `65,536` | — | Configurable |

### Model Aliases & Reasoning Effort Mapping
- **Built-in Model Aliases:** `gemini-pro` / `aistudio-default` → `gemini-4-neon`, `gemini-flash` / `gemini-flash-latest` → `gemini-3.8-flash`, `gemini-pro-latest` → `gemini-3.1-pro-preview`, `gemini-flash-lite-latest` → `gemini-3.5-flash-lite`.
- **OpenAI `reasoning_effort` / `reasoning.effort` Normalization:** Automatically maps `max` / `maximum` / `extra_high` → `xhigh`, `off` / `none` / `disabled` → `minimal`, and clamps levels/budgets strictly to what each target model accepts.

---

## 📸 Studio Showcase & Workspace Views (`v1.4.1` Pro-NOC UI)

All 6 views below run cleanly in the synchronized **Dark Mode** desktop interface (also toggleable live to **Light Mode** from the top bar):

### 1. Pro-NOC Studio Dashboard & Quota Estimator
Real-time telemetry for `http://127.0.0.1:8001`, active model & reasoning level, passive **`Google AI Pro`** + **`$0` CDP Only** pills, persistent **5-hour / Daily (`00:00 PT`) / 7-day** usage meters, live **TPS / TTFT** charting, and 1-click **Goose / T3 Code** launch controls.

![GAISTUDIOPROXY v1.4.0 Studio Dashboard (Dark Mode)](./docs/screenshots/01-dashboard-dark.png)

---

### 2. 1-Click Workflow Automation (Live 8-Step Pipeline Graph)
Automates Profile/ACL checks, Chrome CDP Sign-In (with Human-in-the-Loop pause/resume), Plan & Live Model discovery, Empirical CDP Controls verification, Loopback & `$0` Billing Guard, SSE + Tool Calling readiness, Non-Clobbering Goose/T3 Sync, and optional harness launch in one click.

![GAISTUDIOPROXY v1.4.0 1-Click Workflow Automation Graph (Dark Mode)](./docs/screenshots/02-workflow-automation-dark.png)

---

### 3. Per-Step Status & Isolated Error Log Inspector
Click any step node (`01`–`08`) to inspect its isolated status badge, duration, full diagnostic/error drawer (such as a **Paid Model Gate** block on Step `03`), 1-click **Copy Error Log**, and live step-filtered event stream in `LiveLogViewer`.

![GAISTUDIOPROXY v1.4.0 Per-Step Status and Error Log Inspector (Dark Mode)](./docs/screenshots/03-workflow-error-log-dark.png)

---

### 4. Model, Thinking Level, Plan-Aware Gating & Run Settings
Tune `gemini-4-*`, `gemini-3.*`, and `gemini-2.5-*` models with automatic **Plan-Aware Gating**, switch quickly with **Preset: Coding** or **Preset: Research**, configure **Transport Engine (Billing Boundary)**, adjust **Thinking Level**, **Temperature / Top P**, **Native System Instructions**, **`<5 ms` Local Titles**, and **4×5 Run Safety Settings** live on the fly.

![GAISTUDIOPROXY v1.4.0 Model and Run Settings (Dark Mode)](./docs/screenshots/04-model-settings-dark.png)

---

### 5. Google AI Studio Chat History Manager (`/library`)
Browse, filter, open, or selectively clean up saved AI Studio Playground prompts via a temporary isolated CDP tab without disturbing your active `/prompts/new_chat` proxy session.

![GAISTUDIOPROXY v1.4.0 AI Studio Chat History Manager (Dark Mode)](./docs/screenshots/05-aistudio-history-dark.png)

---

### 6. Local OpenAI Gateway, Non-Clobbering Harness Sync & Live Playground
Verify SSE streaming + Tool Calling in one click with **1-Click Harness Readiness Test**, sync **Goose** & **T3 Code** without clobbering sibling providers, copy ready-to-paste client configs (Goose, T3 Code, OpenCode, cURL, Python SDK), and test prompts directly in the **Built-in Live Chat Playground**.

![GAISTUDIOPROXY v1.4.0 OpenAI Proxy and Harness Studio (Dark Mode)](./docs/screenshots/06-api-gateway-harness-dark.png)

---

## 🧠 Architecture & Security Boundaries

```mermaid
flowchart LR
    C["AI Client\n(Goose / T3 Code / OpenAI SDK)"] -->|"Bearer Auth on 127.0.0.1:8001"| A["Axum Loopback Server\n(64 MiB Limit + Fail-Closed 401/403)"]
    W["8-Step Workflow Engine\n(Per-Step Status + Error Logs)"] -->|"Orchestrates & Verifies"| A
    W -->|"Self-Healing SQLite"| DB["Cross-Laptop cache.db\n(WAL -> DELETE -> Temp -> :memory:)"]
    A -->|"Strict Default: $0 CDP Mode"| G["Billing Guard, Plan Gate &\nHost Allowlist Firewall"]
    G -->|"Job Object / PID Tree + Clean UA"| B["Isolated Chrome CDP\n(Storage.getCookies + Out-of-Band Frames)"]
    B -->|"TLS to Official Hosts Only"| S["Google AI Studio Playground\n(aistudio.google.com)"]
    G -. "Explicit Opt-In Only\n(allow_paid_http_api)" .-> R["Official Gemini REST API"]
```

---

## 🔌 OpenAI API Compatibility & CLI Smoke Test

Point **Goose**, **T3 Code**, **Cursor**, **Cline**, **Continue**, **Open WebUI**, or any OpenAI SDK client to:

```text
Base URL  : http://127.0.0.1:8001/v1
API Key   : <Your Local Proxy API Key inside ACL-locked .env>
Endpoints : GET /v1/models | POST /v1/chat/completions | GET /health | POST /admin/shutdown
```

### Python OpenAI SDK Example

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8001/v1",
    api_key="<YOUR_LOCAL_PROXY_KEY>",
)

stream = client.chat.completions.create(
    model="gemini-4-neon",
    reasoning_effort="high",
    messages=[{"role": "user", "content": "Explain Rust's Ownership model concisely."}],
    stream=True,
)

for chunk in stream:
    delta = chunk.choices[0].delta.content or ""
    print(delta, end="", flush=True)
```

### `--smoke-test` Headless Verification
Boots an ephemeral loopback server, checks zero-secret `/health`, verifies fail-closed `401` on unauthenticated `/v1/models`, validates Billing Guard rejection and Outbound Firewall blocking, and shuts down cleanly without opening a GUI:

```powershell
# Windows
.\gaistudioproxy.exe --smoke-test
```

```bash
# macOS
/Applications/gaistudioproxy.app/Contents/MacOS/gaistudioproxy --smoke-test
```

---

## 🛡️ Security, OPSEC & Privacy Guarantees

- **Strict Loopback Binding (`127.0.0.1` Only):** Proxy endpoints, internal UI APIs, Workflow Automation controls, and `/admin/shutdown` bind exclusively to `127.0.0.1` (`0.0.0.0` binding is refused).
- **Paid API Billing Guard & Plan Gate:** Paid Gemini REST API (`http`) requests are rejected with HTTP `400` unless explicitly unlocked via `allow_paid_http_api`. Models restricted to higher Google AI plans fail fast with HTTP `403` (`model_requires_paid_plan`) before touching AI Studio.
- **Outbound Host Allowlist Firewall:** Validates both initial destination URLs and every HTTP redirect hop (`Policy::none()`, `http2_max_header_list_size(262_144)`) against official Google domains and loopback before leaving the process.
- **Zero Personal Browser SQLite Scraping & Zero In-Page JS Hooks:** Uses isolated Chrome/Edge CDP `--user-data-dir` profiles (`Storage.getCookies`) and observes streaming RPC frames out-of-band without injecting JS hooks into Google pages.
- **User-Only File & Profile ACLs:** Locks down sensitive `.env*` files, Goose `custom_providers/gaistudio_pro.json`, and `chrome_profiles/` directories using Windows NTFS `icacls` and Unix/macOS POSIX `chmod 0600` / `0700`.
- **Automatic Runtime Secret Redaction & Zero-Secret `cache.db`:** Masks cookies, bearer tokens, `SAPISIDHASH`, emails (`al***@gmail.com`), and API keys (`<REDACTED:len=N>`) across UI logs, workflow step error logs, `proxy_lastrun.log`, and SQLite `cache.db`.
- **Binary-Only Distribution:** This repository hosts only compiled desktop release artifacts, verification checksums, documentation, and sanitized Demo Mode screenshots — zero source code, bundled credentials, cookies, telemetry, or personal paths.

---

## 📄 License & Disclaimer

Licensed under the [**MIT License**](./LICENSE) (`Copyright (c) 2026 gaistudioproxy`).

`GAISTUDIOPROXY` (*Google AI Studio Proxy*) is an independent personal productivity tool built to bridge your own authenticated Google AI Studio Playground session into local OpenAI-compatible developer tools. It is **not affiliated with, endorsed by, or sponsored by Google LLC or Block, Inc. (Goose)**. Use responsibly in accordance with your account's terms of service.
