# gaistudioproxy

**v1.0.0 · Windows x64 · Rust + Tauri v2 · Binary-Only Distribution · MIT License**

`gaistudioproxy` is a hardened, loopback-only desktop application that bridges an authenticated **Google AI Studio Playground** (`aistudio.google.com`) browser session to a local **OpenAI-compatible API server** (`http://127.0.0.1:8001/v1`).

Designed for local AI coding agents and desktop clients — including **Goose Desktop**, **Goose Web**, **T3 Code**, and standard **OpenAI SDK** tooling — it runs cleanly side-by-side with other local proxies without colliding on port `8000`.

> [!NOTE]
> **Binary-Only Distribution:** This repository provides the compiled Windows desktop executable (`gaistudioproxy.exe`) via [GitHub Releases](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.0.0) along with verification checksums, documentation, and UI previews.

---

## Key Capabilities

- **Loopback-Only OpenAI-Compatible Proxy (`127.0.0.1:8001`):** Exposes `/v1/models`, `/v1/chat/completions` (streaming SSE & non-streaming), `/health`, and `/admin/shutdown` strictly on `127.0.0.1` (`64 MiB` request body limit for multimodal Vision payloads).
- **Live AI Studio Playground Model Catalog:** Supports the full AI Studio model lineup including `gemini-4-neon`, `gemini-4-hydrogen`, `gemini-4-carbon`, `gemini-4-argon`, `gemini-3.8-flash`, `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, `gemini-3.1-pro-preview`, and `gemini-3-flash-preview`.
- **Per-Model Thinking & Reasoning Controls:** Maps OpenAI `reasoning_effort` / `reasoning.effort` and UI presets with automatic model-aware Thinking Level / Thinking Budget clamping.
- **Live 4×5 Run Safety Settings:** Configure all 4 safety categories × 5 threshold levels (`BLOCK_NONE`, `BLOCK_ONLY_HIGH`, `BLOCK_MEDIUM_AND_ABOVE`, `BLOCK_LOW_AND_ABOVE`, `UNSPECIFIED`) live on the fly.
- **Full Generation Parameters & Agentic Bridge:** Supports `Temperature`, `Top P`, `Default Stop Sequences`, `max_tokens` / `max_completion_tokens`, `response_format`, Vision image inputs, `executableCode` / `codeExecutionResult`, Native System Instructions slot, `<tool_call>` parsing/recovery, and `<5 ms` local instant title generation.
- **Passive Tier & Usage Tracking:** Detects `Google AI Pro` status passively and tracks rolling **5-hour**, **Daily (`00:00 PT`)**, and **7-day** usage estimates persistently across restarts.
- **Client Quick Connect & Native Desktop UX:** Built-in one-click setup and live detection for **Goose Desktop**, **Goose Web**, **T3 Code**, and OpenAI-compatible SDKs, plus synchronized **Dark / Light** native window theming and clean **Exit App** teardown of both proxy and managed browser trees.

---

## Security & `$0` Billing Architecture

1. **Strict `$0` CDP-Only Default (`TRANSPORT_MODE=cdp`):** Routes Playground traffic through your authenticated Google AI Studio session via Chrome DevTools Protocol rather than billed API endpoints.
2. **Paid API Billing Guard:** Official Gemini REST API (`http`) mode is disabled by default and requires explicit user opt-in (`allow_paid_http_api`) plus an API key before any paid endpoint can be invoked.
3. **Outbound Host Allowlist Firewall:** Validates both initial outbound URLs and redirect targets (`Policy::none()`) strictly against official Google AI Studio, Google Auth, and loopback hosts.
4. **Zero SQLite Cookie Scraping & Zero In-Page JS Hooks:** Uses isolated per-profile `--user-data-dir` CDP sessions (`Storage.getCookies`) and out-of-band network frame observation — never reading Chrome SQLite cookie databases or injecting `window.fetch` / `XMLHttpRequest` hooks into Google pages.
5. **Win32 Job Object Child Isolation:** Binds managed browser child processes to a Win32 Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) and terminates only exact spawned PID trees on shutdown without ever touching your personal browser processes.
6. **Fail-Closed Auth & Windows NTFS ACL Locking:** Unauthenticated requests fail closed with HTTP `401`, sensitive local config/provider files are restricted to the current Windows user via `icacls`, and logs redact sensitive tokens automatically.

---

## Screenshots

### Desktop Control Plane (Dark Theme)
![gaistudioproxy Desktop Dashboard (Dark Theme)](docs/screenshots/dashboard-dark.png)

### Live Run Safety Settings Modal (Light Theme)
![gaistudioproxy Live Safety Settings Modal (Light Theme)](docs/screenshots/safety-settings-light.png)

---

## Quick Start (Windows x64)

1. **Download the Binary:** Grab `gaistudioproxy.exe` (`v1.0.0`) from the [v1.0.0 Release page](https://github.com/T77GHOIB/gaistudioproxy/releases/tag/v1.0.0).
2. **Verify Checksum (Recommended):** Compare the downloaded executable against the SHA-256 hash in the [Verification & VirusTotal](#verification--virustotal) section below.
3. **Launch & Authenticate Once:** Run `gaistudioproxy.exe`, navigate to **Accounts / Profiles**, and complete the one-time Google AI Studio Chrome sign-in on your isolated profile.
4. **Connect Your Client:**
   - **Goose Desktop / Web & T3 Code:** Open **Quick Connect** inside `gaistudioproxy` to write/sync the local provider configuration automatically.
   - **OpenAI SDK / HTTP Clients:** Point your OpenAI-compatible client to:
     - **Base URL:** `http://127.0.0.1:8001/v1`
     - **API Key:** Copy the generated local proxy key from the Dashboard.

### Example `curl` Request

```powershell
curl http://127.0.0.1:8001/v1/chat/completions `
  -H "Content-Type: application/json" `
  -H "Authorization: Bearer YOUR_LOCAL_PROXY_KEY" `
  -d '{
    "model": "gemini-3.8-flash",
    "messages": [
      { "role": "user", "content": "Hello from gaistudioproxy!" }
    ]
  }'
```

### Headless Smoke Test CLI

You can verify loopback startup, configuration binding, and clean shutdown without keeping a window open:

```cmd
.\gaistudioproxy.exe --smoke-test
```

---

## Verification & VirusTotal

| Artifact | Value |
| --- | --- |
| **Version** | `v1.0.0` (Windows x64) |
| **Filename** | `gaistudioproxy.exe` |
| **File Size** | `16,239,616` bytes (`15.49 MiB`) |
| **SHA-256** | `b76c93f161be74fcada0b1a8fa6a45fccde15a32962f69ad21d4b7d763c3cb5f` |
| **VirusTotal Detection** | **`0/68`** — *No security vendors flagged this file as malicious* (`2026-12-01 08:27:42 UTC`) |
| **VirusTotal Report** | [View Live Report on VirusTotal](https://www.virustotal.com/gui/file/b76c93f161be74fcada0b1a8fa6a45fccde15a32962f69ad21d4b7d763c3cb5f) |

Verify locally in PowerShell after downloading:

```powershell
(Get-FileHash -Path ".\gaistudioproxy.exe" -Algorithm SHA256).Hash.ToLowerInvariant()
# Expected: b76c93f161be74fcada0b1a8fa6a45fccde15a32962f69ad21d4b7d763c3cb5f
```

![VirusTotal 0/68 Clean Scan Verification](docs/screenshots/virustotal-0-68.png)

---

## License

Released under the [MIT License](LICENSE) (`Copyright (c) 2026 gaistudioproxy`).
