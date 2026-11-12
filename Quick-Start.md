# Quick Start

> Get Camelid running and talking, three ways: the desktop app (easiest), the command line, or a build from source. Copy-paste ready.

**Contents**

- [Path 1: Desktop app](#path-1-desktop-app)
- [Path 2: Command line](#path-2-command-line)
- [Path 3: Build from source](#path-3-build-from-source)
- [Your first API call](#your-first-api-call)
- [Terminal chat](#terminal-chat)
- [Smoke-testing an install](#smoke-testing-an-install)
- [When something fails closed](#when-something-fails-closed)

> [!NOTE]
> Model downloads vary from small embedding files to multi-gigabyte chat models. Budget disk, memory, and download time using [[Model Catalog]] and the app's model-fit information.

## Path 1: Desktop app

The shortest route: install, then download a model from the app's **Models** page.

**Windows 10 or 11 (x86_64)**

```powershell
irm https://raw.githubusercontent.com/timtoole02/Camelid/main/scripts/get-desktop-windows.ps1 | iex
```

Installs the signed app per user and bundles the CUDA runtime. A compatible NVIDIA driver is still required for CUDA; without one, Camelid uses the CPU. Windows needs the WebView2 runtime, which is preinstalled on current Windows 10/11 (the bundle ships the bootstrapper otherwise).

**macOS 12 or newer (Apple Silicon)**

```bash
curl -fsSL https://raw.githubusercontent.com/timtoole02/Camelid/main/scripts/get-desktop-macos.sh | bash
```

Downloads the release DMG, verifies its published SHA-256, installs `/Applications/Camelid Desktop.app`, and launches it. Run the same command again to update — models and settings survive. Pin a version with `... | bash -s -- v0.8.1`.

> [!NOTE]
> The macOS bundle is ad-hoc signed and **not notarized**. The script path avoids Gatekeeper because command-line downloads carry no quarantine attribute. If you download the DMG in a browser instead, approve it under **System Settings → Privacy & Security**, or run `xattr -cr` on the installed app.

Open the app, go to **Models**, pick a row, download a model that fits your host, then load it. Read the card's support or validation status before starting.

## Path 2: Command line

Download an engine archive for your platform from the [latest release](https://github.com/timtoole02/Camelid/releases/latest), unpack it, then:

```bash
camelid pull 3b_instruct_q8
camelid serve --model models/Llama-3.2-3B-Instruct-Q8_0.gguf
```

`serve` listens on `127.0.0.1:8181`, serves the OpenAI-compatible API, and opens the chat UI in your browser. Pass `--no-open` to keep it headless.

Run `camelid pull` with no argument to list the catalog. Pull IDs resolve by unique substring — if a fragment matches several rows, Camelid lists the matches rather than guessing.

On macOS, an engine archive downloaded through a browser is quarantined:

```bash
xattr -d com.apple.quarantine ./camelid 2>/dev/null || true
```

## Path 3: Build from source

The React/Vite web UI in `frontend/` is compiled into the binary, so build the frontend first and `cargo` embeds it — one binary, no separate Node process at runtime:

```bash
git clone https://github.com/timtoole02/Camelid.git
cd Camelid
(cd frontend && npm ci && npm run build)
cargo build --release --locked --bin camelid
```

Camelid uses the toolchain pinned in [`rust-toolchain.toml`](https://github.com/timtoole02/Camelid/blob/main/rust-toolchain.toml) (currently Rust 1.95.0). On Ubuntu hosts that expose an older distro `cargo`, `source "$HOME/.cargo/env"` first, or use `scripts/with-rustup-cargo.sh`.

The binary lands at `./target/release/camelid`. See [[Installation & Platforms]] for CUDA/Metal build details and [`docs/CONTRIBUTOR_QUICKSTART.md`](https://github.com/timtoole02/Camelid/blob/main/docs/CONTRIBUTOR_QUICKSTART.md) for the development setup.

## Your first API call

With the server running, read the loaded model ID and send a chat completion:

```bash
curl -s http://127.0.0.1:8181/v1/models
```

```bash
curl http://127.0.0.1:8181/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Llama 3.2 3B Instruct",
    "messages": [{"role": "user", "content": "Why is local inference useful?"}],
    "max_tokens": 128,
    "temperature": 0
  }'
```

`temperature: 0` is greedy and deterministic — the mode every parity claim is made in. Add `"stream": true` for SSE. The whole surface is in [[API Reference]].

## Terminal chat

No browser needed:

```bash
camelid chat
```

`chat` attaches to a running `camelid serve` — or spawns one — opens a supported-model picker, and streams responses in a full-screen TUI. Switch models in-session with `/models`, or use `--plain` for an inline REPL. See [[Interfaces]].

## Smoke-testing an install

TinyLlama 1.1B Chat Q8_0 is the project's long-standing baseline row: small (~1.2 GB), CPU-friendly, and with a known deterministic greedy output that makes it a quick way to prove an install end to end.

> [!NOTE]
> TinyLlama keeps its runtime admission, but **full current-gate support is on hold** pending a tokenizer-reference refresh (it now tokenizes with the model's own SentencePiece merges). The token IDs below are the historical baseline reference; treat this as an install smoke test, not a support certificate. See [`STATUS.md`](https://github.com/timtoole02/Camelid/blob/main/docs/reference/STATUS.md#tinyllama-11b-chat-q8_0).

```bash
camelid pull tinyllama
camelid serve --model models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf --threads 4
```

Greedy generation of one token from the `hello` chat prompt must produce token id **`29907`**, which decodes to **`"C"`**:

```bash
curl -s http://127.0.0.1:8181/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "tinyllama-q8",
    "messages": [{"role": "user", "content": "hello"}],
    "max_tokens": 1,
    "temperature": 0
  }'
```

The five-token deterministic continuation is `[29907, 13946, 368, 29991, 2266]` → `"Certainly! Here"`. This historical reference is recorded in [`QA_SMALL_MODEL_PARITY_MATRIX.md`](https://github.com/timtoole02/Camelid/blob/main/docs/release/QA_SMALL_MODEL_PARITY_MATRIX.md).

To run the full 50-token comparison against a reference `llama-server`, see [[Reproducing Parity Audits]].

## When something fails closed

Camelid returns typed errors for blocked models or request shapes. Admitted runnable rows instead display their validation limits; an amber numerical-variance warning is not a verified-support claim. Common cases:

| Symptom | Cause | Fix |
|---|---|---|
| Model loads but generation refuses | The artifact or requested route is not admitted for generation | Check [[Compatibility & Evidence]] and the model's exact API/execution boundary |
| `unsupported_*` JSON envelope | The route or request field is not implemented | See the fail-closed table in [[API Reference]] |
| Unrecognized quantization | Format outside the supported set | See the quantization table in [[Model Catalog]] |
| Non-loopback bind refused | Authentication or transport requirements are missing | Configure a key plus TLS, or explicitly acknowledge the missing protection; see [[Remote Chat]] and [[Configuration & Deployment]] |

`GET /api/capabilities` is the machine-readable answer to "what does this build actually support right now" — it mirrors the ledger row for row.

---

Next: [[Model Catalog]] · [[Interfaces]] · [[API Reference]] · [[Compatibility & Evidence]]
