<div align="center">

# ⚡ gaistudioproxy

### **Turn Your Authenticated Google AI Studio Playground Session Into a Hardened, Loopback-Only OpenAI Desktop Proxy — Built in Native Rust + Tauri v2 With Zero Unexpected API Billing.**

[![Download Windows](https://img.shields.io/badge/Windows-v1.0.0_(x64)-1f6feb?style=for-the-badge&logo=windows)](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/gaistudioproxy.exe)
[![Download macOS arm64](https://img.shields.io/badge/macOS-v1.0.0_(Apple_Silicon_arm64)-333333?style=for-the-badge&logo=apple)](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/gaistudioproxy_1.0.0_macos-arm64.dmg)
[![VirusTotal 0/68](https://img.shields.io/badge/VirusTotal_(Win_EXE)-0_%2F_68_Clean-2ea44f?style=for-the-badge&logo=virustotal)](https://www.virustotal.com/gui/file/b76c93f161be74fcada0b1a8fa6a45fccde15a32962f69ad21d4b7d763c3cb5f)
[![Engine](https://img.shields.io/badge/Engine-Rust_%2B_Tauri_v2-dea584?style=for-the-badge&logo=rust)](#-architecture--security-boundaries)
[![Billing Guard](https://img.shields.io/badge/Billing_Guard-%240_CDP--Only_Default-16a34a?style=for-the-badge)](#-architecture--security-boundaries)
[![Catalog](https://img.shields.io/badge/Models-12_Verified_Models-8957e5?style=for-the-badge)](#-supported-model-catalog--thinking-matrix)

**Native Rust + Tauri v2 Desktop App (Windows x64 `0 / 68` VirusTotal Clean & macOS Apple Silicon `arm64`) · Loopback-Only `127.0.0.1:8001` · Strict `$0` CDP-Only Default · Child Process Tree Isolation · Native Dark / Light Theme**

[⬇️ Windows `.exe` (v1.0.0)](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/gaistudioproxy.exe) · [⬇️ macOS `arm64` `.dmg` (v1.0.0)](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/gaistudioproxy_1.0.0_macos-arm64.dmg) · [Capabilities](#-key-capabilities-at-a-glance) · [Model Matrix](#-supported-model-catalog--thinking-matrix) · [Feature Showcase](#-feature-showcase) · [Security Architecture](#-architecture--security-boundaries) · [Checksums & VirusTotal](#-verify-binary-integrity)

</div>

---

## 🔥 Why gaistudioproxy?

AI coding agents and local assistants — including **Goose Desktop**, **Goose Web**, **T3 Code**, Cursor, Cline, Continue, and custom OpenAI SDK scripts — expect a standard OpenAI-compatible `Chat Completions` server. Using paid cloud API keys directly for heavy iterative tool-calling sessions can rack up unexpected charges quickly, while brittle scraper proxies risk credential exposure, orphan Chrome processes, or port conflicts.

**`gaistudioproxy` v1.0.0** solves all of that in a **single, self-contained Windows desktop executable** compiled with Rust + Tauri v2 (`0 / 68` VirusTotal Clean), with zero Python runtime dependencies:

- **Strict `$0` CDP-Only Default + Paid API Billing Guard:** Routes Playground turns over Chrome DevTools Protocol (`TRANSPORT_MODE=cdp`) using your authenticated Google AI Studio Web session (`aistudio.google.com`). Official billed Gemini REST API (`http`) mode stays locked out unless you explicitly enable the Paid API opt-in (`allow_paid_http_api`).
- **Port-Isolated Loopback Server (`127.0.0.1:8001`):** Defaults to port `8001` on loopback-only `127.0.0.1` (up to `64 MiB` request body limit for multimodal Vision payloads), running cleanly side-by-side without colliding on port `8000`.
- **Full AI Studio Playground Controls Live On-the-Fly:** Adjust **Default Model**, **Thinking Level / Budget**, **Temperature**, **Top P**, **Output Length**, **Default Stop Sequences**, **4×5 Live Run Safety Settings**, **Native System Instructions Slot**, **Google Search Grounding**, **URL Context**, **Code Execution**, and **Google Maps Grounding** without restarting Goose or T3 Code.
- **Agentic Coding & `<5 ms` Instant Title Engine:** Parses multi-turn `<tool_call>` XML/JSON streams monotonically, recovers partial post-tool boundaries, generates Goose conversation titles locally in `<5 ms`, supports `response_format`, and handles `executableCode` / `codeExecutionResult`.
- **Zero Orphan Chrome Processes & Clean Exit App:** Binds every managed Chrome CDP child process to a Win32 Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) and terminates only its own exact spawned PID tree on shutdown — **never** touching your personal browser.
- **1-Click Client Setup & Quota Awareness:** Includes live client detection and one-click provider sync for **Goose Desktop / Web** and **T3 Code**, passive `Google AI Pro` tier detection, and a persistent **5-hour / Daily (`00:00 PT`) / 7-day** usage estimator.

---

## ⬇️ Download & Quick Start

**System Requirements:**
- **Windows 10 / 11 (x64):** Chrome or Edge installed. No Python, Node.js, or Rust toolchain required.
- **macOS Apple Silicon (`arm64` / M1–M4):** macOS 10.15+ with Google Chrome, Microsoft Edge, Brave, or Chromium installed.

### Windows (x64)
1. Download **`gaistudioproxy.exe`** (`v1.0.0`) from [**GitHub Releases → `v1.0.0`**](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.0.0).
2. *(Recommended)* Verify the SHA-256 checksum using PowerShell below.
3. Double-click **`gaistudioproxy.exe`**, open **Accounts**, and click **Sign In (Chrome)** to complete your one-time Google AI Studio login inside an isolated `chrome_profiles/<name>` directory.
4. Connect your client via **Quick Connect** (**Sync Goose** / **Refresh T3 Cache**) or point any OpenAI-compatible client to `http://127.0.0.1:8001/v1`.

### macOS Apple Silicon (`arm64`)
1. Download **`gaistudioproxy_1.0.0_macos-arm64.dmg`** (or `.app.zip`) from [**GitHub Releases → `v1.0.0`**](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.0.0).
2. Open the DMG and drag **`gaistudioproxy.app`** into `/Applications`.
3. Because the macOS build uses ad-hoc signing (`apple-darwin` CI build), clear the Gatekeeper quarantine attribute if macOS prompts on first launch:
   ```bash
   xattr -cr /Applications/gaistudioproxy.app
   ```
4. Launch **`gaistudioproxy`**, sign in once under **Accounts → Sign In (Chrome)** (data stored cleanly under `~/Library/Application Support/gaistudioproxy`), and connect Goose / T3 Code / OpenAI clients to `http://127.0.0.1:8001/v1`.

### 🔒 Verify Binary Integrity

| Platform | File | Size | SHA-256 | VirusTotal |
| :--- | :--- | :--- | :--- | :--- |
| **Windows x64** (`v1.0.0`) | [`gaistudioproxy.exe`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/gaistudioproxy.exe) | `16,239,616` bytes (`15.49 MiB`) | `b76c93f161be74fcada0b1a8fa6a45fccde15a32962f69ad21d4b7d763c3cb5f` | [**`0 / 68` Clean**](https://www.virustotal.com/gui/file/b76c93f161be74fcada0b1a8fa6a45fccde15a32962f69ad21d4b7d763c3cb5f) |
| **macOS `arm64`** (`v1.0.0`) | [`gaistudioproxy_1.0.0_macos-arm64.dmg`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/gaistudioproxy_1.0.0_macos-arm64.dmg) | `5,126,653` bytes (`4.89 MiB`) | `d1a0b33ea77761f5cbb6474d78372cf27f76ffe67fb8072920b20324d76c3813` | — |
| **macOS `arm64`** (`v1.0.0`) | [`gaistudioproxy_1.0.0_macos-arm64.app.zip`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/gaistudioproxy_1.0.0_macos-arm64.app.zip) | `5,003,723` bytes (`4.77 MiB`) | `3fe1ae4699f5a22c019ade920fcc46577d944c58caeac4531921cc7619eb8a94` | — |

Verify locally after downloading:

```powershell
# Windows (PowerShell)
(Get-FileHash -Path ".\gaistudioproxy.exe" -Algorithm SHA256).Hash.ToLowerInvariant()
# Expected: b76c93f161be74fcada0b1a8fa6a45fccde15a32962f69ad21d4b7d763c3cb5f
```

```bash
# macOS (Terminal)
shasum -a 256 gaistudioproxy_1.0.0_macos-arm64.dmg gaistudioproxy_1.0.0_macos-arm64.app.zip
```

> [!NOTE]
> The Windows x64 executable (`gaistudioproxy.exe`) passed VirusTotal with **`0 / 68`** security vendor detections (`2026-12-01 08:27:42 UTC`). The macOS Apple Silicon (`aarch64-apple-darwin`) artifacts were compiled natively in CI with `cargo clippy -- -D warnings`, `cargo test`, and `--smoke-test` verified; separate [`SHA256_macos-arm64.txt`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/SHA256_macos-arm64.txt) checksums are included in Release `v1.0.0`.

![VirusTotal 0/68 Clean Verification](./docs/screenshots/07-virustotal-0-68.png)

---

## ✨ Key Capabilities at a Glance

| Module | What It Does | Highlights |
| :--- | :--- | :--- |
| **📊 Runtime Dashboard** | Live telemetry, quota windows & billing status | Tracks **Session Ready**, **CDP Transport / `$0` Billing Guard**, **Requests Served**, **Local Instant Titles**, passive **Google AI Pro** tier, and persistent **5h / Daily (`00:00 PT`) / 7d** usage bars |
| **👤 Isolated Accounts** | Multi-profile Google AI Studio session manager | Per-profile `chrome_profiles/<name>` isolation, interactive Chrome OAuth login launcher, `Cookies Synced` metadata status, and 1-click profile switching |
| **⚙️ Playground Settings** | Real-time AI Studio Playground parameter control | Presets (`Preset: Coding`, `Preset: Research`), model-aware `thinking_level` / `thinking_budget` clamping, `Temperature` / `Top P` locks, `Output Length`, `Default Stop Sequences`, **Grounding / URL Context / Code Execution / Maps**, and `Media Resolution` |
| **🛡️ 4×5 Run Safety Modal** | Live safety threshold matrix applied on the fly | Interactive 5-level sliders (`Off`, `Block None`, `Block Few`, `Block Some`, `Block Most`) for **Harassment**, **Hate**, **Sexually Explicit**, and **Dangerous Content** (`All Off` vs `Custom` preset sync) |
| **🤖 Agentic OpenAI Bridge** | High-fidelity SSE & non-streaming OpenAI adapter | Supports `/v1/chat/completions` (`64 MiB` Vision upload limit), `<tool_call>` parsing + JSON repair, monotonic delta streaming, `response_format`, Native System Instructions slot, `<5 ms` local title replies, and `1M` context compaction |
| **🔌 Client Quick Connect** | Instant client configuration & snippet hub | One-click **Sync Goose** (`custom_providers/gaistudio_pro.json` locked with NTFS ACLs), live **Goose Desktop / Goose Web / T3 Code** detection, plus copyable **Python OpenAI SDK** and **cURL SSE** snippets |
| **📜 Live Redacted Logs** | Real-time color-coded observability stream | Filter by `INIT`, `REQUEST`, `CDP`, `TOOL`, `VISION`, `GUARDRAIL`, `FIREWALL`, `ERROR`; inline text search, auto-scroll toggle, `Copy Filtered`, `Export .log`, and automatic token/header redaction (`proxy_lastrun.log` → `proxy_prevrun.log`) |
| **🖥️ Native Desktop Shell** | Synchronized Light/Dark UX & deterministic exit | Native window frame theme synchronization (`Dark Mode` / `Light Mode`), dirty-state protection during polling, native **Exit App** shutdown of Axum + Chrome CDP Job Object tree, and headless `--smoke-test` CLI |

---

## 🧠 Supported Model Catalog & Thinking Matrix

All models below expose **`1,000,000` token context windows** and **Vision image support** (`64 MiB` request body limit):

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

## 📸 Feature Showcase

### 1. Native Desktop Dashboard & Persistent Quota Estimator (Dark Mode)
Monitor **Session Ready** state, **Chrome CDP (`$0` API Billing)** isolation, live model/thinking status, passive **Google AI Pro** tier status, **5-hour / Daily (`00:00 PT`) / 7-day** usage meters, and one-click client detection (**Goose Desktop**, **Goose Web**, **T3 Code**) in a synchronized Dark/Light native window.

![gaistudioproxy Desktop Dashboard (Dark Theme)](./docs/screenshots/01-dashboard-dark.png)

---

### 2. Isolated Google AI Studio Chrome Profiles
Keep multiple Google accounts cleanly separated inside per-profile ACL-protected `chrome_profiles/<name>` directories — with zero SQLite cookie scraping. Launch an isolated Chrome window to complete sign-in once, then switch active profiles on demand.

![Isolated Chrome Profiles](./docs/screenshots/02-accounts-profiles.png)

---

### 3. Live Model, Thinking & AI Studio Playground Settings
Tune `gemini-4-*`, `gemini-3.*`, and `gemini-2.5-*` models, switch quickly with **Preset: Coding** or **Preset: Research**, configure **Transport Engine (Billing Boundary)**, adjust **Thinking Level**, **Temperature / Top P**, **Native System Instructions**, **`<5ms` Local Instant Title Generation**, and toggle Playground tools (**Google Search Grounding**, **URL Context**, **Code Execution**, **Google Maps**) without restarting connected clients.

![Live Playground & Thinking Settings](./docs/screenshots/03-settings-thinking.png)

---

### 4. On-the-Fly 4×5 Run Safety Settings Modal (Light Mode)
Inspect and override all 4 safety categories (**Harassment**, **Hate**, **Sexually Explicit**, **Dangerous Content**) across all 5 thresholds (`Off`, `Block None`, `Block Few`, `Block Some`, `Block Most`) live on the next Playground turn.

![Live 4x5 Run Safety Settings Modal (Light Theme)](./docs/screenshots/04-safety-settings-modal.png)

---

### 5. One-Click Client Quick Connect (Goose, T3 Code & OpenAI SDK)
Write `custom_providers/gaistudio_pro.json` protected by Windows NTFS `icacls` permissions, inspect loopback endpoints (`http://127.0.0.1:8001/v1`), or copy ready-to-run **OpenAI Python SDK** and **cURL SSE Stream** examples directly from the UI.

![Client Quick Connect](./docs/screenshots/05-quick-connect.png)

---

### 6. Live Redacted Runtime Logs & Diagnostics
Inspect every initialization, request, CDP turn, `<tool_call>` extraction, Vision payload, guardrail check, and firewall event in real time — protected by `SecretRedactor` so raw API keys, cookies, or `Authorization` headers never touch screen or disk logs.

![Live Redacted Runtime Logs](./docs/screenshots/06-live-logs.png)

---

## 🏗️ Architecture & Security Boundaries

```mermaid
flowchart LR
    C["AI Client\n(Goose / T3 Code / OpenAI SDK)"] -->|"Bearer Auth on 127.0.0.1:8001"| A["Axum Loopback Server\n(64 MiB Limit + Fail-Closed 401)"]
    A -->|"Strict Default: $0 CDP Mode"| G["Billing Guard &\nHost Allowlist Firewall"]
    G -->|"Win32 Job Object + Clean Desktop UA"| B["Isolated Chrome CDP\n(Storage.getCookies + Out-of-Band Frames)"]
    B -->|"TLS to Official Hosts Only"| S["Google AI Studio Playground\n(aistudio.google.com)"]
    G -. "Explicit Opt-In Only\n(allow_paid_http_api)" .-> R["Official Gemini REST API"]
```

1. **Strict Loopback Binding:** Proxy endpoints, internal UI state, and `/admin/shutdown` bind exclusively to `127.0.0.1` (`0.0.0.0` binding is forbidden).
2. **`$0` CDP-Only Default + Paid Billing Guard:** Paid Gemini REST API (`http`) requests are rejected with HTTP `400` unless explicitly unlocked via `allow_paid_http_api`.
3. **Outbound Host Allowlist Firewall:** Validates both initial destination URLs and HTTP redirect hops (`Policy::none()`, `http2_max_header_list_size(262_144)`) strictly against official Google AI Studio, Google Auth, and loopback hosts.
4. **Zero SQLite Scraping & Zero In-Page JS Hooks:** Reads session state solely via isolated CDP `--user-data-dir` profiles (`Storage.getCookies`) and observes streaming RPC payloads out-of-band without mutating page `fetch`/`XMLHttpRequest` prototypes.
5. **Win32 Job Object Child Isolation:** Attaches spawned Chrome CDP processes to an RAII `ChildJobGuard` (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) and cleanly terminates only its exact spawned PID tree on **Exit App** — never running broad `taskkill /IM chrome.exe`.
6. **Fail-Closed Auth & NTFS ACL Locking:** Unauthenticated requests return HTTP `401`, `/admin/shutdown` verifies both Bearer token and loopback peer, sensitive `.env*` / provider JSON files are locked to the current Windows user with `icacls`, and `SecretRedactor` scrubs sensitive material from all logs and errors.

---

## 🔌 API Endpoints, Client Integration & CLI

### Loopback HTTP Surface (`http://127.0.0.1:8001`)

| Endpoint | Method | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `/v1/models`, `/models` | `GET` | `Authorization: Bearer` | Returns the full model catalog & metadata (`1,000,000` context window, Vision capabilities) |
| `/v1/chat/completions`, `/chat/completions` | `POST` | `Authorization: Bearer` | OpenAI-compatible streaming (`SSE`) & non-streaming generation (`64 MiB` limit) |
| `/health` | `GET` | Loopback read-only | Safe runtime status & quota/billing metadata (**zero secrets/tokens**) |
| `/admin/shutdown` | `POST` | `Bearer` + Loopback IP | Gracefully tears down Axum server and managed Chrome CDP Job Object tree |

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
    messages=[
        {"role": "user", "content": "Explain Rust's Ownership model concisely."}
    ],
    stream=True,
)

for chunk in stream:
    delta = chunk.choices[0].delta.content or ""
    print(delta, end="", flush=True)
```

### PowerShell `curl` SSE Test

```powershell
curl.exe -N http://127.0.0.1:8001/v1/chat/completions `
  -H "Content-Type: application/json" `
  -H "Authorization: Bearer <YOUR_LOCAL_PROXY_KEY>" `
  -d '{"model":"gemini-3.8-flash","stream":true,"messages":[{"role":"user","content":"Hello from gaistudioproxy!"}]}'
```

### Headless Smoke Test CLI

Verify ephemeral loopback binding, zero-secret `/health` response, fail-closed `401` enforcement, Billing Guard rejection, and clean teardown from the terminal without opening a desktop window:

```cmd
.\gaistudioproxy.exe --smoke-test
```

---

## 🛡️ Safety, Privacy & Distribution Notice

- **Bring Your Own Google Session:** `gaistudioproxy` automates your own local browser profile exclusively to bridge your authenticated AI Studio Playground session over loopback. Never share your generated proxy API key, `.env*` files, or `chrome_profiles/` directories.
- **No Cloud Telemetry:** All routing telemetry, logs, and usage estimators stay strictly local on your Windows machine.
- **Binary-Only Distribution:** This repository hosts the official compiled Windows desktop binary release (`gaistudioproxy.exe` `v1.0.0`), verification checksums, documentation, and sanitized showcase screenshots.

---

## 📄 License

Released under the [**MIT License**](./LICENSE) (`Copyright (c) 2026 gaistudioproxy`).
