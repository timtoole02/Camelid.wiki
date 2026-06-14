# Quick Start

> Build Camelid, load the canonical **TinyLlama 1.1B Chat Q8_0** gate, and confirm the deterministic first token (`29907` / `"C"`) and a 50-token parity smoke. Copy-paste ready.

**Contents**
- [Why TinyLlama first](#why-tinyllama-first)
- [Build from source](#build-from-source)
- [Get the model](#get-the-model)
- [Serve it](#serve-it)
- [Confirm the first token](#confirm-the-first-token-29907--c)
- [50-token parity smoke](#50-token-parity-smoke)
- [Prebuilt binary](#prebuilt-binary-alternative)

> [!IMPORTANT]
> The crate, binary, and command are all **`camelid`** (env vars `CAMELID_*`). Do not substitute the legacy `backendinference` name — it is forbidden by the repo's public-scrub CI ([D2](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/DECISIONS.md)).

## Why TinyLlama first

TinyLlama 1.1B Chat Q8_0 is Camelid's **verified support gate** — the one row used to prove the engine end-to-end. It's small (~1.1 GB), runs comfortably on CPU, and has a known deterministic greedy output, which makes it the right first run. See [[Compatibility & Evidence]] for the full ledger; any GGUF that isn't an exact supported row **fails closed** with a typed error.

## Build from source

The web UI is compiled into the binary, so build the frontend first and `cargo` embeds it (one binary, no separate Node process at runtime):

```bash
git clone https://github.com/timtoole02/Camelid.git
cd Camelid
(cd frontend && npm ci && npm run build)   # bundles the web UI
cargo build --release                       # embeds it into the binary
```

> [!NOTE]
> Camelid requires Rust/Cargo **1.87+**. On Ubuntu hosts that expose an older distro `cargo`, `source "$HOME/.cargo/env"` first (or use `scripts/with-rustup-cargo.sh`).

## Get the model

`camelid pull` fetches a known-good Q8_0 GGUF into `./models` (most GGUFs on the web are other quantizations and fail closed):

```bash
./target/release/camelid pull                 # list the supported models
./target/release/camelid pull tinyllama       # download TinyLlama 1.1B Chat Q8_0
```

This writes `models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf` (the default path the parity harness expects).

## Serve it

```bash
./target/release/camelid serve \
  --model models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf \
  --threads 4
```

The server listens on `127.0.0.1:8181`, serves the OpenAI-style API, and **opens the chat UI in your browser** (pass `--no-open` to disable). Confirm the loaded row:

```bash
curl -s http://127.0.0.1:8181/v1/models
```

## Confirm the first token (`29907` / `"C"`)

Greedy (`temperature: 0`) generation of one token from the `"hello"` chat prompt must produce token id **`29907`**, which decodes to **`"C"`**. Replace `model` with the `id` returned by `/v1/models` if it differs:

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

Expected first generated content: `C`. The five-token deterministic continuation is `[29907, 13946, 368, 29991, 2266]` → `"Certainly! Here"`. This reference is recorded in [`QA_SMALL_MODEL_PARITY_MATRIX.md`](https://github.com/timtoole02/Camelid/blob/main/docs/release/QA_SMALL_MODEL_PARITY_MATRIX.md).

## 50-token parity smoke

The repo ships a harness that runs the same prompt through Camelid **and** a reference `llama-server` and compares prompt tokens, generated token ids, and text. With Camelid serving on `:8181` and a reference `llama-server` on `:8183`:

```bash
node scripts/chat-parity-tinyllama.mjs \
  --backend http://127.0.0.1:8181 \
  --llama-url http://127.0.0.1:8183 \
  --model models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf \
  --model-id tinyllama-q8 \
  --message hello \
  --max-tokens 50 \
  --require-prompt-match --require-generated-match
```

**Pass signal:** `first_divergent_token_index = -1` (no divergence) and the process exits `0`. A non-`-1` index is the first token where Camelid and the reference disagree. See [[Reproducing Parity Audits]] for the full audit set and other rows.

## Prebuilt binary (alternative)

If you'd rather not build, grab a release binary (the UI is baked in):

```bash
# macOS (Apple Silicon)
curl -L https://github.com/timtoole02/Camelid/releases/latest/download/camelid-macos-arm64.tar.gz | tar -xz
cd camelid-macos-arm64
xattr -d com.apple.quarantine ./camelid 2>/dev/null || true   # allow the unsigned binary to run
./camelid pull tinyllama
./camelid serve --model models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf
# Linux (x86_64): camelid-linux-x86_64.tar.gz
```

---

Next: [[Compatibility & Evidence]] · [[API Reference]] · [[Reproducing Parity Audits]]
