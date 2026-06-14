# API Reference

> The HTTP surface Camelid serves on `127.0.0.1:8181`: OpenAI-style generation, health/discovery, Camelid-native model management, a partial read-only llama-server compatibility layer, and the routes that **fail closed**. Routes are extracted from `src/api/`. Base URL below is `http://127.0.0.1:8181`.

**Contents**
- [Health & discovery](#health--discovery)
- [OpenAI-compatible generation](#openai-compatible-generation)
- [Camelid-native model management](#camelid-native-model-management)
- [llama-server compatibility (partial, read-only)](#llama-server-compatibility-partial-read-only)
- [Fail-closed routes](#fail-closed-routes)

> [!NOTE]
> Camelid exposes a **narrow but real** OpenAI-compatible subset. Unsupported fields and routes return **typed errors** rather than fake output. Capability reporting (`/api/capabilities`) mirrors the [[Compatibility & Evidence|support ledger]] row-for-row.

## Health & discovery

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Liveness probe. |
| GET | `/v1/health` | OpenAI-style health probe. |
| GET | `/v1/models` | List currently loaded model(s); `id` comes from GGUF metadata. |
| GET | `/v1/models/:model` | Metadata for one loaded model. |
| GET | `/api/capabilities` | Typed capability + `model_compatibility` rows; the machine-readable mirror of the support ledger. |

```bash
curl -s http://127.0.0.1:8181/health
curl -s http://127.0.0.1:8181/v1/health
curl -s http://127.0.0.1:8181/v1/models
curl -s http://127.0.0.1:8181/v1/models/tinyllama-q8
curl -s http://127.0.0.1:8181/api/capabilities
```

## OpenAI-compatible generation

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/chat/completions` | Chat completion; add `"stream": true` for SSE. Greedy with `"temperature": 0`. |
| POST | `/v1/completions` | Text completion; supports `"stream": true` (Camelid's stable SSE path). |

```bash
# Chat (greedy). Replace "model" with the id from /v1/models.
curl -s http://127.0.0.1:8181/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "tinyllama-q8",
    "messages": [{"role": "user", "content": "Say hello in one sentence."}],
    "max_tokens": 64,
    "temperature": 0
  }'
```

```bash
# Text completion, streamed via SSE
curl -N http://127.0.0.1:8181/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "tinyllama-q8", "prompt": "Hello", "max_tokens": 16, "temperature": 0, "stream": true}'
```

> [!NOTE]
> **Parity receipts:** add `"camelid_receipt": true` to a greedy `/v1/chat/completions` or `/v1/completions` request to emit a sealed, independently re-verifiable record of the run (`camelid verify-receipt`). Sampled runs are stamped `reproducible: false`. A receipt verifies one request — it never changes the support ledger. See [`RECEIPTS.md`](https://github.com/timtoole02/Camelid/blob/main/RECEIPTS.md).

## Camelid-native model management

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/models/load` | Load a GGUF by path; fails closed if the row is unsupported. |
| POST | `/api/models/unload` | Unload the current model. |
| GET | `/api/models/current` | The currently loaded model + readiness. |
| GET | `/api/models/metadata` | Parsed GGUF metadata for the loaded model. |
| GET | `/api/models/tokenizer` | Loaded tokenizer info. |
| POST | `/api/models/tokenizer/encode` | Encode text → token ids (loaded tokenizer). |
| POST | `/api/models/tokenizer/decode` | Decode token ids → text (loaded tokenizer). |
| GET | `/api/telemetry/stream` | SSE live inference telemetry (drives the WebUI Inference Observatory; see [`TELEMETRY.md`](https://github.com/timtoole02/Camelid/blob/main/docs/TELEMETRY.md)). |
| GET | `/api/execution-plan` | Current execution-plan view. |

```bash
curl -s http://127.0.0.1:8181/api/models/load \
  -H "Content-Type: application/json" \
  -d '{"path": "models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf"}'

curl -s http://127.0.0.1:8181/api/models/current
curl -s http://127.0.0.1:8181/api/models/metadata
curl -s http://127.0.0.1:8181/api/models/tokenizer
curl -s http://127.0.0.1:8181/api/models/tokenizer/encode -H "Content-Type: application/json" -d '{"text": "hello"}'
curl -s http://127.0.0.1:8181/api/models/tokenizer/decode -H "Content-Type: application/json" -d '{"tokens": [29907]}'
curl -N http://127.0.0.1:8181/api/telemetry/stream
curl -s -X POST http://127.0.0.1:8181/api/models/unload
```

## llama-server compatibility (partial, read-only)

These mirror llama-server's *shape* for client expectations only. Read-only discovery is support-contract-aware (readiness fails closed unless the loaded exact row is supported and generation-ready); local paths are redacted. Camelid does not copy source or claim full parity.

| Method | Path | Purpose / boundary |
|---|---|---|
| GET | `/props` | Read-only server props (support-aware). |
| GET | `/slots` | Read-only slot view (support-aware). |
| GET | `/models` | **Partial:** currently loaded Camelid models only, paths redacted. |
| POST | `/models/load` | Partial llama-server-style load. |
| POST | `/tokenize` | Loaded supported tokenizer only; `with_pieces=true` returns bounded id/piece objects. |
| POST | `/detokenize` | Loaded supported tokenizer only. |
| POST | `/apply-template` | Loaded supported template only. |
| POST | `/completion` | **Partial** non-streaming generation: maps `prompt` (text or token-id array) + `n_predict`/`max_tokens` onto Camelid's generation path. `stream=true` is **not** supported here — use `/v1/completions`. |

```bash
curl -s http://127.0.0.1:8181/props
curl -s http://127.0.0.1:8181/slots
curl -s http://127.0.0.1:8181/models
curl -s http://127.0.0.1:8181/tokenize    -H "Content-Type: application/json" -d '{"content": "hello", "with_pieces": true}'
curl -s http://127.0.0.1:8181/detokenize  -H "Content-Type: application/json" -d '{"tokens": [29907]}'
curl -s http://127.0.0.1:8181/completion   -H "Content-Type: application/json" -d '{"prompt": "hello", "n_predict": 16}'
```

## Fail-closed routes

Registered for client compatibility but **typed-unsupported** in v0.1 — each returns a stable JSON error envelope (e.g. `unsupported_embeddings`, `unsupported_responses`). Multimodal chat content is also rejected with `unsupported_multimodal_content`.

| Method | Path(s) | Error |
|---|---|---|
| POST | `/v1/embeddings`, `/embedding`, `/embeddings` | `unsupported_embeddings` |
| POST | `/v1/rerank`, `/v1/reranking`, `/rerank`, `/reranking` | `unsupported_reranking` |
| POST | `/v1/responses` | `unsupported_responses` |
| POST | `/v1/messages` | `unsupported_messages` |
| POST | `/infill` | `unsupported_llama_server_infill` |
| GET | `/metrics` | `unsupported_llama_server_metrics` |

```bash
# Returns a typed unsupported-error JSON envelope, not output:
curl -s http://127.0.0.1:8181/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{"model": "tinyllama-q8", "input": "hello"}'
```

> [!NOTE]
> The roadmap for growing this surface (discovery → tokenizer/template utilities → native `/completion` → control plane) is sequenced in [`ROADMAP.md`](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md); unsupported fields stay typed errors until implemented and tested.

---

Next: [[Reproducing Parity Audits]] · [[Architecture]]
