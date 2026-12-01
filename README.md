<div align="center">

# ⚡ GAISTUDIOPROXY — Google AI Studio Proxy

### **Turn Your Authenticated Google AI Studio Playground Session Into a Hardened, Loopback-Only OpenAI Agentic API — Built in Native Rust + Tauri v2 With Strict `$0` CDP-Only Billing Isolation.**

[![Download v1.0.0](https://img.shields.io/badge/Download-v1.0.0_(Win64_%7C_macOS_arm64)-1f6feb?style=for-the-badge)](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.0.0)
[![VirusTotal Win64 0/68](https://img.shields.io/badge/VirusTotal_Win64-0_%2F_68_Clean-2ea44f?style=for-the-badge&logo=virustotal)](https://www.virustotal.com/gui/file/c1ffb86a72001a199c4145edab5c595d9a31cd156292b2e3f00f43415ec35adc)
[![VirusTotal macOS 1/60](https://img.shields.io/badge/VirusTotal_macOS-1_%2F_60_(59_Clean)-d97706?style=for-the-badge&logo=virustotal)](https://www.virustotal.com/gui/file/177d9e3758e733e4cb7a8f508d05cf327562783fe4d06321cfd10ecabee91ecb)
[![Platform](https://img.shields.io/badge/Platform-Windows_x64_%7C_macOS_arm64-0078D6?style=for-the-badge)](#-download--installation)
[![Built With](https://img.shields.io/badge/Built_With-Rust_%2B_Tauri_v2-DEA584?style=for-the-badge&logo=rust)](#-architecture--security-boundaries)
[![Bind](https://img.shields.io/badge/Bind-127.0.0.1:8001_Loopback_Only-16A34A?style=for-the-badge)](#-security-opsec--privacy-guarantees)
[![Billing Guard](https://img.shields.io/badge/Billing_Guard-%240_CDP--Only_Default-16A34A?style=for-the-badge)](#-why-gaistudioproxy)
[![Catalog](https://img.shields.io/badge/Catalog-12_Verified_Models-8957e5?style=for-the-badge)](#-supported-model-catalog--thinking-matrix)

**GAISTUDIOPROXY = Google AI Studio Proxy** *(a local desktop bridge tool for AI coding agents & OpenAI SDK clients)* · **Native Rust + Tauri v2 Standalone Binaries · Strict `$0` CDP-Only Default · Zero SQLite Cookie Scraping · Zero Cloud Telemetry**

[⬇️ Download v1.0.0](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.0.0) · [Capabilities](#-key-capabilities-at-a-glance) · [Model Matrix](#-supported-model-catalog--thinking-matrix) · [Dark Studio Showcase](#-studio-showcase--workspace-views) · [Security Architecture](#-architecture--security-boundaries) · [SHA-256 & VirusTotal](#-verify-binary-integrity--virustotal-results)

</div>

---

## 🔥 What is GAISTUDIOPROXY?

**`GAISTUDIOPROXY`** (*Google AI Studio Proxy*) is a hardened, loopback-only desktop tool (`127.0.0.1:8001`) that bridges your own authenticated **Google AI Studio Playground** (`aistudio.google.com`) web session into a full **OpenAI-compatible Agentic API (`v1/chat/completions`, `v1/models`)**.

Built for **Goose Desktop**, **Goose Web**, **T3 Code**, Cursor, Cline, Continue, Open WebUI, and OpenAI SDK workflows, `GAISTUDIOPROXY` eliminates Python/Node runtime hassles, accidental API billing, and orphan Chrome processes in a single **native Rust + Tauri v2 executable**:

- 🔒 **Strict `$0` CDP-Only Default + Paid API Billing Guard:** Routes every turn over Chrome DevTools Protocol (`TRANSPORT_MODE=cdp`) through your authenticated AI Studio Playground session. The official billed Gemini REST API (`http`) stays completely disabled unless you explicitly enable `allow_paid_http_api`.
- 🔌 **Loopback Port Isolation (`127.0.0.1:8001`):** Defaults to port `8001` on `127.0.0.1` only (`64 MiB` body limit for Vision payloads), so it runs side-by-side cleanly with other local proxies on port `8000` (e.g., [GGSP](https://github.com/T77GHOIB/ggsp)).
- 🎛️ **Live AI Studio Playground Controls On-the-Fly:** Adjust **Default Model**, **Thinking Level / Budget**, **Temperature**, **Top P**, **Output Length**, **Default Stop Sequences**, **4×5 Live Run Safety Settings**, **Native System Instructions Slot**, **Google Search Grounding**, **URL Context**, **Code Execution**, and **Google Maps Grounding** without restarting Goose or T3 Code.
- 🛠️ **Agentic Tool-Calling & `<5 ms` Instant Title Engine:** Streams monotonic `<tool_call>` XML/JSON deltas with JSON repair and partial boundary recovery, answers Goose title generation locally in `<5 ms`, supports `response_format`, and handles `executableCode` / `codeExecutionResult`.
- 🧹 **Win32 Job Object & Clean Child-Tree Exit:** Binds managed Chrome processes to an OS Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) on Windows or process-tree signal on macOS, cleanly shutting down only its own spawned PID tree on **Exit App**.
- 🦢 **1-Click Client Quick Connect & Quota Estimator:** Live status detection and 1-click setup for **Goose Desktop**, **Goose Web**, and **T3 Code**, passive **`Google AI Pro`** plan detection, and persistent **5-hour / Daily (`00:00 PT`) / 7-day** usage meters.

---

## ⬇️ Download & Installation

**System Requirements:** Windows 10/11 (64-bit) with Chrome or Edge **or** macOS 10.15+ Apple Silicon (`arm64` / M1–M4) with Google Chrome, Microsoft Edge, Brave, or Chromium installed. Zero Python, Node.js, or Rust runtime dependencies required.

### Windows 10 / 11 (`x64`)
1. Download **`gaistudioproxy.exe`** from [**GitHub Releases → `v1.0.0`**](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.0.0) and place it in any folder.
2. *(Recommended)* Verify the SHA-256 hash below before launching.
3. Open **Accounts**, click **Sign In (Chrome)** to complete your one-time Google AI Studio login inside an isolated `chrome_profiles/<name>` folder, then use **Quick Connect** (**Sync Goose** / **Refresh T3 Cache**) or connect any OpenAI client to `http://127.0.0.1:8001/v1`.

### macOS Apple Silicon (`arm64`)
1. Download **`gaistudioproxy_1.0.0_macos-arm64.dmg`** from [**GitHub Releases → `v1.0.0`**](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.0.0), open it, and drag **`gaistudioproxy.app`** into **`Applications`**.
2. Clear the macOS quarantine attribute once in Terminal before first launch *(required for unsigned community builds)*:
   ```bash
   xattr -cr /Applications/gaistudioproxy.app
   ```
3. Launch **`gaistudioproxy.app`**, sign in once under **Accounts → Sign In (Chrome)** (data is stored cleanly in `~/Library/Application Support/gaistudioproxy`), and connect Goose / T3 Code / OpenAI clients to `http://127.0.0.1:8001/v1`.

### 🔒 Verify Binary Integrity & VirusTotal Results

| Release | Platform | File | Size | SHA-256 | VirusTotal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`v1.0.0`** *(Latest)* | **Windows 10/11 (`x64`)** | [`gaistudioproxy.exe`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/gaistudioproxy.exe) | `18,957,312` bytes (`18.08 MiB`) | `C1FFB86A72001A199C4145EDAB5C595D9A31CD156292B2E3F00F43415EC35ADC` | [**`0 / 68` Clean**](https://www.virustotal.com/gui/file/c1ffb86a72001a199c4145edab5c595d9a31cd156292b2e3f00f43415ec35adc) |
| **`v1.0.0`** *(Latest)* | **macOS Apple Silicon (`arm64`)** | [`gaistudioproxy_1.0.0_macos-arm64.dmg`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/gaistudioproxy_1.0.0_macos-arm64.dmg) | `6,796,767` bytes (`6.48 MiB`) | `177D9E3758E733E4CB7A8F508D05CF327562783FE4D06321CFD10ECABEE91ECB` | [**`1 / 60`** (`59/60` Clean)*](https://www.virustotal.com/gui/file/177d9e3758e733e4cb7a8f508d05cf327562783fe4d06321cfd10ecabee91ecb) |
| **`v1.0.0`** | **Checksums** | [`SHA256SUMS.txt`](https://github.com/T77GHOIB/gaistudioproxy/releases/download/v1.0.0/SHA256SUMS.txt) | `188` bytes | — | — |

*\*Transparency note on macOS DMG (`1/60`): `59 / 60` engines reported `Undetected`; `Microsoft` flagged `Trojan:Script/Wacatac.C!ml` (a common generic ML heuristic on unsigned `.dmg` containers). Both Windows and macOS binaries were compiled natively with pure-Rust TLS (`rustls-tls`) from the same audited Rust source with `cargo clippy -- -D warnings`, `cargo test`, and `--smoke-test` passing.*

Verify locally before running:

```powershell
# Windows (PowerShell)
(Get-FileHash .\gaistudioproxy.exe -Algorithm SHA256).Hash
```

```bash
# macOS (Terminal)
shasum -a 256 gaistudioproxy_1.0.0_macos-arm64.dmg
```

> [!NOTE]
> Always confirm your local SHA-256 digest matches [`SHA256SUMS.txt`](SHA256SUMS.txt) in this repository or on the GitHub Release page.

<div align="center">

<table>
  <tr>
    <th align="center">Windows x64 — <code>0 / 68</code> Clean (<a href="https://www.virustotal.com/gui/file/c1ffb86a72001a199c4145edab5c595d9a31cd156292b2e3f00f43415ec35adc">View VirusTotal Report</a>)</th>
    <th align="center">macOS Apple Silicon <code>arm64</code> DMG — <code>1 / 60</code> (59 Clean) (<a href="https://www.virustotal.com/gui/file/177d9e3758e733e4cb7a8f508d05cf327562783fe4d06321cfd10ecabee91ecb">View VirusTotal Report</a>)</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://www.virustotal.com/gui/file/c1ffb86a72001a199c4145edab5c595d9a31cd156292b2e3f00f43415ec35adc">
        <img src="./docs/screenshots/07-virustotal-win64.png" alt="VirusTotal Report Win64 0/68 Clean" width="100%" />
      </a>
    </td>
    <td align="center">
      <a href="https://www.virustotal.com/gui/file/177d9e3758e733e4cb7a8f508d05cf327562783fe4d06321cfd10ecabee91ecb">
        <img src="./docs/screenshots/08-virustotal-macos-arm64.png" alt="VirusTotal Report macOS arm64 DMG 1/60" width="100%" />
      </a>
    </td>
  </tr>
</table>

</div>

---

## ✨ Key Capabilities at a Glance

| Module | What It Does | Highlights |
| :--- | :--- | :--- |
| **📊 Runtime Dashboard** | Live telemetry, quota meters & billing status | Tracks **Session Ready**, **CDP Transport / `$0` Billing Guard**, **Requests & `<5 ms` Local Titles**, passive **`Google AI Pro`** plan tier, and persistent **5-hour / Daily (`00:00 PT`) / 7-day** usage meters |
| **👤 Isolated Accounts** | Multi-profile Google AI Studio session manager | Per-profile ACL-protected `chrome_profiles/<name>` isolation, interactive Chrome OAuth login launcher, `Cookies Synced` metadata status, and 1-click profile switching |
| **⚙️ Playground Settings** | Real-time AI Studio Playground parameter control | Presets (`Preset: Coding`, `Preset: Research`), model-aware `thinking_level` / `thinking_budget` clamping, `Temperature` / `Top P` locks, `Output Length`, `Default Stop Sequences`, **Search / URL Context / Code Execution / Maps**, and `Media Resolution` |
| **🛡️ 4×5 Run Safety Modal** | Live safety threshold matrix applied on the fly | Interactive 5-level sliders (`Off`, `Block none`, `Few`, `Some`, `Most`) for **Harassment**, **Hate**, **Sexually Explicit**, and **Dangerous Content** (`All Off` vs `Custom` preset sync) |
| **🤖 Agentic OpenAI Bridge** | High-fidelity SSE & non-streaming OpenAI adapter | Supports `/v1/chat/completions` (`64 MiB` Vision payload limit), `<tool_call>` parsing + JSON repair, monotonic delta streaming, `response_format`, Native System Instructions slot, `<5 ms` local title replies, and `1M` context compaction |
| **🔌 Client Quick Connect** | Instant client configuration & snippet hub | One-click **Sync Goose** (`custom_providers/gaistudio_pro.json` ACL-locked), **Refresh T3 Cache**, live **Goose Desktop / Goose Web / T3 Code** detection, copyable **OpenAI Python SDK** + **cURL SSE** snippets, and Firewall host pills |
| **📜 Live Redacted Logs** | Real-time color-coded observability stream | Filter by `INIT`, `REQUEST`, `CDP`, `TOOL`, `VISION`, `GUARDRAIL`, `FIREWALL`, `ERROR`; inline text search, `Auto-scroll: ON`, `Copy Filtered`, `Export .log`, and automatic token/header redaction (`proxy_lastrun.log` → `proxy_prevrun.log`) |
| **🖥️ Native Desktop Shell** | Synchronized Dark/Light UX & deterministic exit | Synchronized window frame theming, dirty-state protection during polling, native **Exit App** shutdown of Axum + Chrome child PID tree, and headless `--smoke-test` CLI |

---

## 🧠 Supported Model Catalog & Thinking Matrix

All `12` catalog models expose **`1,000,000` token context windows** and **Vision image support** (`64 MiB` request body limit):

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

## 📸 Studio Showcase & Workspace Views

All 6 views below run cleanly in the synchronized **Dark Mode** desktop interface (also toggleable live to **Light Mode** from the top bar):

### 1. Dashboard & Persistent Quota Estimator
Displays live `http://127.0.0.1:8001` endpoint health, `<5 ms` local title count, active model & `thinking_level`, passive **`Google AI Pro`** + **`$0` CDP Only** pills, persistent **5-hour / Daily (`00:00 PT`) / 7-day** usage meters, live client detection (**Goose Desktop**, **Goose Web UI**, **T3 Code Desktop**), and recent redacted activity.

![GAISTUDIOPROXY Dashboard (Dark Mode)](./docs/screenshots/01-dashboard-dark.png)

---

### 2. Isolated Google AI Studio Chrome Profiles
Keep multiple Google accounts cleanly separated inside per-profile ACL-protected `chrome_profiles/<name>` directories — with zero SQLite scraping. Launch an isolated Chrome window to complete sign-in once, then re-sync or switch active profiles cleanly.

![Isolated Chrome Profiles (Dark Mode)](./docs/screenshots/02-accounts-dark.png)

---

### 3. Live Model, Thinking & AI Studio Playground Settings
Tune `gemini-4-*`, `gemini-3.*`, and `gemini-2.5-*` models, switch quickly with **Preset: Coding** or **Preset: Research**, manage **Transport Engine (Billing Boundary)**, adjust **Thinking Level**, **Temperature / Top P**, **Native System Instructions Slot**, **`<5ms` Local Instant Title Generation**, and toggle Playground tools live on the fly.

![Playground & Thinking Settings (Dark Mode)](./docs/screenshots/03-settings-dark.png)

---

### 4. On-the-Fly 4×5 Run Safety Settings Modal
Inspect and override all 4 safety categories (**Harassment**, **Hate**, **Sexually Explicit**, **Dangerous Content**) across all 5 thresholds (`Off`, `Block none`, `Few`, `Some`, `Most`) and apply changes live on the very next Playground prompt without restarting the proxy.

![Live 4x5 Run Safety Settings Modal (Dark Mode)](./docs/screenshots/04-safety-modal-dark.png)

---

### 5. One-Click Client Quick Connect & Host Allowlist Firewall
Inspect copy-ready **Goose Custom Provider JSON**, **OpenAI Python SDK**, **cURL SSE Stream**, and **T3 Code (Goose ACP & OpenAI / Codex)** configuration snippets alongside the enforced pre-connect **Outbound Host Allowlist Firewall** pills.

![Client Quick Connect and Firewall (Dark Mode)](./docs/screenshots/05-quick-connect-dark.png)

---

### 6. Live Redacted Runtime Logs & Diagnostics
Filter up to `1,000` live redacted log entries across `INIT`, `REQUEST`, `CDP`, `TOOL`, `VISION`, `GUARDRAIL`, `FIREWALL`, and `ERROR` tags, search inline, pause/resume `Auto-scroll`, copy filtered lines, or export sanitized `proxy_lastrun.log` snapshots.

![Live Redacted Runtime Logs (Dark Mode)](./docs/screenshots/06-live-logs-dark.png)

---

## 🧠 Architecture & Security Boundaries

```mermaid
flowchart LR
    C["AI Client\n(Goose / T3 Code / OpenAI SDK)"] -->|"Bearer Auth on 127.0.0.1:8001"| A["Axum Loopback Server\n(64 MiB Limit + Fail-Closed 401)"]
    A -->|"Strict Default: $0 CDP Mode"| G["Billing Guard &\nHost Allowlist Firewall"]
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
Boots an ephemeral loopback server, checks zero-secret `/health`, verifies fail-closed `401` on unauthenticated `/v1/models`, validates Billing Guard rejection and SSE streaming, and shuts down cleanly without opening a GUI:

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

- **Strict Loopback Binding (`127.0.0.1` Only):** Proxy endpoints, internal UI commands, and `/admin/shutdown` bind exclusively to `127.0.0.1` (`0.0.0.0` binding is refused).
- **Paid API Billing Guard:** Paid Gemini REST API (`http`) requests are rejected with HTTP `400` unless explicitly unlocked via `allow_paid_http_api`.
- **Outbound Host Allowlist Firewall:** Validates both initial destination URLs and every HTTP redirect hop (`Policy::none()`, `http2_max_header_list_size(262_144)`) against official Google domains and loopback before leaving the process.
- **Zero Personal Browser SQLite Scraping & Zero In-Page JS Hooks:** Uses isolated Chrome/Edge CDP `--user-data-dir` profiles (`Storage.getCookies`) and observes streaming RPC frames out-of-band without injecting JS hooks into Google pages.
- **User-Only File ACLs:** Locks down sensitive `.env*` files and Goose `custom_providers/gaistudio_pro.json` using Windows `icacls` and Unix `chmod 0600`.
- **Automatic Runtime Secret Redaction (`SecretRedactor`):** Masks cookies, bearer tokens, `SAPISIDHASH`, and API keys (`<REDACTED:len=N>`) across UI logs and `proxy_lastrun.log`.
- **Binary-Only Distribution:** This repository hosts only compiled desktop release artifacts, verification checksums, documentation, and sanitized screenshots — zero bundled credentials, cookies, telemetry, or personal paths.

---

## 📄 License & Disclaimer

Licensed under the [**MIT License**](./LICENSE) (`Copyright (c) 2026 gaistudioproxy`).

`GAISTUDIOPROXY` (*Google AI Studio Proxy*) is an independent personal productivity tool built to bridge your own authenticated Google AI Studio Playground session into local OpenAI-compatible developer tools. It is **not affiliated with, endorsed by, or sponsored by Google LLC or Block, Inc. (Goose)**. Use responsibly in accordance with your account's terms of service.
