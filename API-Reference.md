# API Reference

> A guide to the HTTP surface `camelid serve` exposes on `127.0.0.1:8181`: OpenAI-compatible generation, the Responses API, embeddings and reranking, model and catalog management, runtime controls, Workspace, a partial llama-server compatibility layer, Prometheus metrics, and the routes that still **fail closed**. Routes are extracted from `src/api/`. Base URL below is `http://127.0.0.1:8181`.

**Contents**

- [Health & discovery](#health--discovery)
- [OpenAI-compatible generation](#openai-compatible-generation)
- [Responses & Conversations](#responses--conversations)
- [Embeddings & reranking](#embeddings--reranking)
- [Model management](#model-management)
- [Model catalog](#model-catalog)
- [Runtime & telemetry](#runtime--telemetry)
- [Workspace & agent](#workspace--agent)
- [Knowledge Library](#knowledge-library)
- [llama-server compatibility](#llama-server-compatibility)
- [Fail-closed routes](#fail-closed-routes)
- [Local product APIs](#local-product-apis)
- [Authentication](#authentication)

> [!NOTE]
> Camelid exposes a **narrow but real** OpenAI-compatible subset. Unsupported fields and routes return **typed errors** rather than fake output. `/api/capabilities` mirrors the [[support ledger|Compatibility & Evidence]] row for row and is the machine-readable answer to what this build supports right now.

## Health & discovery

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Liveness probe. |
| GET | `/v1/health` | OpenAI-style health probe; reports `loaded_now`, `generation_ready`, and `vision_ready`. |
| GET | `/v1/models` | List loaded model(s), with llama-server-style public `meta` and no local paths. |
| GET | `/v1/models/:model` | Metadata for one loaded model. |
| GET | `/api/capabilities` | Typed capability + `model_compatibility` rows; the machine-readable mirror of the support ledger. |
| GET | `/api/execution-plan`, `/execution-plan` | The live execution plan — `selected_backend`, `prefill_path`, `decode_path`. |

```bash
curl -s http://127.0.0.1:8181/v1/health
curl -s http://127.0.0.1:8181/v1/models
curl -s http://127.0.0.1:8181/api/capabilities
curl -s http://127.0.0.1:8181/api/execution-plan
```

Check `/api/capabilities` for model admission and support level, and `/v1/health` for loaded/generation/vision readiness. Admitted runnable rows can permit chat without a Verified/Supported label. Route presence alone does not establish readiness.

## OpenAI-compatible generation

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/chat/completions` | Chat completion; `"stream": true` for SSE. Greedy with `"temperature": 0`. |
| POST | `/v1/completions` | Text completion; supports `"stream": true`. |

```bash
curl -s http://127.0.0.1:8181/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Llama 3.2 3B Instruct",
    "messages": [{"role": "user", "content": "Say hello in one sentence."}],
    "max_tokens": 64,
    "temperature": 0
  }'
```

Supported on these routes:

- **Sampling.** Beyond `temperature`, `top_p`, `top_k`, and `seed`: `min_p`, `typical_p`, `top_n_sigma`, `min_keep`, `presence_penalty`, `frequency_penalty`, `repeat_penalty`, `penalty_last_n`, and `logit_bias` (llama.cpp semantics). On CUDA, `min_p` can run on the GPU behind `CAMELID_CUDA_MIN_P_SAMPLING=1` ([[Configuration & Deployment]]).
- **SSE streaming.** `stream_options.include_usage` appends one terminal chunk (`choices: []`) carrying a `usage` object whose token counts equal the non-streaming response for the same request.
- **Structured output.** `response_format`, `json_schema`, and `grammar` compile through LLGuidance against the loaded tokenizer's exact byte vocabulary. Unsupported schemas fail closed *before* generation. Streaming constrained generation and raw-completion constraints remain unsupported.
- **Multi-choice.** 1–8 independent, reproducibly seeded choices. Not with streaming, receipts, or logprobs.
- **Logprobs.** OpenAI-shaped `logprobs`/`top_logprobs` on chat; the parallel-array shape on legacy completions. Non-streaming, single choice.
- **Local function tools**, on rows marked `tool_capable` in the ledger.
- **Vision.** The hash-pinned Bonsai 27B Q1/Q2 rows accept one local PNG/JPEG `image_url` data part when `/v1/health` reports `vision_ready=true`. Remote URLs, multiple images, and audio/video are typed-unsupported.

> [!NOTE]
> **Parity receipts:** add `"camelid_receipt": true` to a greedy request to emit a sealed, independently re-verifiable record of the run (`camelid verify-receipt`). Sampled runs are stamped `reproducible: false`. A receipt verifies one request — it never changes the support ledger. See [`RECEIPTS.md`](https://github.com/timtoole02/Camelid/blob/main/docs/reference/RECEIPTS.md).

## Responses & Conversations

The Responses API is **stateless by default**, with opt-in durable SQLite state in the current implementation. Generation uses the same evidence-gated chat core. The [Responses storage contract](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/RESPONSES_STORAGE.md) documents persistence; model-support claims remain separate.

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/responses` | Create a response. String/message input, instructions, local function tools, typed SSE events, usage, cancellation, text/JSON formats. |
| GET · DELETE | `/v1/responses/:id` | Fetch or delete a stored response. |
| POST | `/v1/conversations` | Create a conversation. |
| GET · POST · DELETE | `/v1/conversations/:id` | Fetch, update, or delete a conversation. |
| GET · POST | `/v1/conversations/:id/items` | List or append conversation items. |
| GET · DELETE | `/v1/conversations/:id/items/:item_id` | Fetch or delete one item. |

Manual `function_call` / `function_call_output` continuation items are supported. Current persistence behavior is:

- Omitted `store` or `store: false` does not save a retrievable Response; `store: true` saves the terminal Response and its reconstructed context.
- `previous_response_id` loads a stored context and appends the current input. Prior `instructions` are not inherited.
- A `conversation` ID loads ordered conversation items and appends the current input/output, even with `store: false`. It cannot be combined with `previous_response_id`.
- `Idempotency-Key` requires `store: true`: the same request replays the saved Response, while reuse with a different request returns `409 idempotency_key_conflict`.
- Streaming persistence commits before the terminal completed/incomplete event. An early disconnect does not leave a partial Response or conversation turn.

`CAMELID_RESPONSES_DB` selects the SQLite path. Storage limits (512 canonical items, 1 MiB per item, 8 MiB reconstructed context) do not replace the loaded model's token/context gate. Background jobs, hosted built-in tools, and multimodal Responses input remain unsupported. These implementation details follow the current storage guide and adapter; older stateless-only summary bullets in the compatibility document have not caught up.

## Embeddings & reranking

Supported for the **exact Nomic v1.5 Q8_0 row**.

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/embeddings`, `/embeddings`, `/embedding` | One string or a bounded batch → OpenAI-compatible float embeddings plus exact tokenizer usage. |
| POST | `/v1/rerank`, `/v1/reranking`, `/rerank`, `/reranking` | Stable cosine-similarity ranking with Nomic query/document prefixes. |

Base64/token-id inputs, generic encoders, cross-encoder classifier ranking, GPU execution, and family-wide compatibility are typed-unsupported. (Knowledge Library indexing can use a separate GPU encoder; `/v1/embeddings` stays on the supported CPU lane.) Contract: [`docs/architecture/EMBEDDINGS.md`](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/EMBEDDINGS.md).

## Model management

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/models/load` | Load a GGUF by path; fails closed if the row is unsupported. |
| POST | `/api/models/unload` | Unload the current model. |
| POST | `/api/models/inspect` | Inspect a GGUF without loading it. |
| GET | `/api/models/current` | Currently loaded model + readiness. |
| GET | `/api/models/metadata` | Parsed GGUF metadata for the loaded model. |
| GET · POST | `/api/models/verify` | Verification status / verify the current model. |
| GET · POST | `/api/models/default` | Read or set the default model. |
| GET | `/api/models/local` | Scan the models directory for local GGUFs. |
| POST | `/api/models/local/delete` | Delete a local model file. |
| POST | `/api/models/quantize` | Requantize a GGUF (`input_path`, optional `output_path`, `quant_type` `q8_0`/`q4_0`/`q4_k_m`, default `q4_k_m`); returns a receipt. |
| GET | `/api/models/tokenizer` | Loaded tokenizer info. |
| POST | `/api/models/tokenizer/encode` | Encode text → token ids. |
| POST | `/api/models/tokenizer/decode` | Decode token ids → text. |
| GET | `/api/models/runnable-receipt` | The runnable-lane receipt for the loaded row. |
| POST | `/api/models/runnable-smoke` | Run the runnable-lane smoke check. |

```bash
curl -s http://127.0.0.1:8181/api/models/load \
  -H "Content-Type: application/json" \
  -d '{"path": "models/Llama-3.2-3B-Instruct-Q8_0.gguf"}'

curl -s http://127.0.0.1:8181/api/models/current
curl -s http://127.0.0.1:8181/api/models/tokenizer/encode \
  -H "Content-Type: application/json" -d '{"text": "hello"}'
curl -s -X POST http://127.0.0.1:8181/api/models/unload
```

Relative paths that exist from the working directory are used there; otherwise the models directory is the fallback. Absolute paths are used as given. The restricted LAN model selector accepts only permitted direct filenames in the models directory. See [[Installation & Platforms]].

## Model catalog

These back the desktop and web **Models** page.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/models/catalog` | The curated catalog ([[Model Catalog]]). |
| POST | `/api/models/catalog/fit` | Ask whether a row fits this host — a **capacity** signal, never a support claim. |
| POST | `/api/models/catalog/install` | Start a catalog download. |
| GET | `/api/models/catalog/downloads` | In-flight download progress. |
| POST | `/api/models/catalog/cancel` | Cancel a download. |
| POST | `/api/models/catalog/ack` | Acknowledge a completed download. |

## Runtime & telemetry

| Method | Path | Purpose |
|---|---|---|
| GET · POST | `/api/runtime/gpu` | Read or set GPU acceleration state live. |
| GET | `/api/runtime/memory` | Runtime memory analytics. |
| POST | `/api/runtime/kv-cache/purge` | Purge the KV cache. |
| GET · POST | `/api/runtime/lan-sharing` | Read, or turn on/off, the separately authenticated LAN Chat listener (status includes its port, URL, and key). Loopback + local UI only. |
| GET | `/api/telemetry/stream` | SSE live inference telemetry; drives the UI's Inference Observatory. |
| GET · POST | `/api/generation/sessions` | List or create generation sessions. |
| POST | `/api/generation/preflight` | Validate a generation request before running it. |
| GET | `/metrics` | **Prometheus** text: HTTP/generation latency, failure counters, prompt/decode token totals, cache outcomes, queue/slot gauges, process RSS, CUDA VRAM. |

`/metrics` carries no model, prompt, path, secret, or user labels, and is API-key protected when server authentication is on. It is Camelid operational telemetry — not llama-server metric-name parity, and not a throughput claim. Telemetry event schema: [`docs/TELEMETRY.md`](https://github.com/timtoole02/Camelid/blob/main/docs/TELEMETRY.md).

## Workspace & agent

Read-only Workspace sessions over a local folder, used by the web UI's **Workspace** surface.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/agent/workspace/models` | Models compatible with Workspace (`tool_capable` rows). |
| GET | `/api/agent/workspace/browse` | Browse the workspace tree. |
| GET | `/api/agent/workspace/threads` | List threads. |
| GET · DELETE | `/api/agent/workspace/threads/:id` | Fetch or delete a thread. |
| POST · DELETE | `/api/agent/workspace/threads/:id/compact` | Compact a thread, or undo compaction. |
| POST | `/api/agent/workspace/sessions` | Create a session. |
| GET · DELETE | `/api/agent/workspace/sessions/:id` | Session status, or cancel. |
| GET | `/api/agent/workspace/sessions/:id/events` | Stream session events. |
| POST | `/api/agent/workspace/sessions/:id/messages` | Send a message. |
| POST | `/api/agent/workspace/sessions/:id/decisions` | Answer an approval prompt. |

Contract: [`docs/architecture/WORKSPACE_CLI.md`](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/WORKSPACE_CLI.md). Behavior and boundaries: [[Interfaces]].

## Knowledge Library

The persistent document store behind Chat's document attachments, collections, and citations ([[Chat Features]]). Stored in `documents_rag.sqlite3` on the engine host ([[Configuration & Deployment]]).

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/documents` | List library documents. |
| POST | `/api/documents/ingest` | Upload one document (base64 in JSON; file ≤ 64 MB, else `413 document_too_large`). |
| POST | `/api/documents/search` | Search documents — keyword, or hybrid keyword + meaning when the Nomic embedding row is present. |
| DELETE | `/api/documents/:id` | Delete a document (and remove it from every collection). |
| GET | `/api/documents/:id/source` | A document's stored source, as JSON, for the document viewer. |
| POST | `/api/documents/citation/resolve` | Resolve and verify a citation against the source bytes. |
| GET | `/api/documents/index-status` | Background embedding-index progress. |
| GET · POST | `/api/collections` | List or create collections. |
| PATCH · DELETE | `/api/collections/:id` | Rename or delete a collection (documents stay in the library). |
| POST | `/api/collections/:id/documents` | Add documents to a collection. |
| DELETE | `/api/collections/:id/documents/:doc_id` | Remove one document from a collection. |
| GET · POST | `/api/folders` | List or add watched folders. |
| DELETE | `/api/folders/:id` | Stop watching a folder. |
| POST | `/api/folders/:id/scan` | Rescan a watched folder now. |

The restricted LAN Chat surface does not serve these routes. Chat **Memory** has no server API; it lives in the browser's storage ([`docs/MEMORY.md`](https://github.com/timtoole02/Camelid/blob/main/docs/MEMORY.md)).

## llama-server compatibility

These mirror llama-server's *shape* for client expectations only. Read-only discovery is support-contract-aware, and local paths are redacted. Camelid does not copy source or claim full parity.

| Method | Path | Purpose / boundary |
|---|---|---|
| GET | `/props` | Read-only server props: default generation settings, slot count, chat-template metadata. `POST` is unsupported. |
| GET | `/slots` | One read-only entry per admissible streaming slot, with `fail_on_no_slot=1` handling. Per-slot task identity and progress are engine-wide values repeated on busy entries. `POST` is unsupported. |
| GET | `/models` | **Partial:** currently loaded Camelid models only, paths redacted. |
| POST | `/models/load` | Narrow local-path alias over `/api/models/load`. |
| POST | `/tokenize` | Loaded supported tokenizer only; `with_pieces=true` returns bounded id/piece objects. |
| POST | `/detokenize` | Loaded supported tokenizer only. |
| POST | `/apply-template` | Loaded supported template only; no-inference utility returning a `prompt` string. |
| POST | `/completion` | **Partial** non-streaming generation: maps `prompt` (text or token-id array) + `n_predict`/`max_tokens` + supported sampler fields + stop sequences onto Camelid's generation path. `stream=true` is **not** supported here — use `/v1/completions`. |

```bash
curl -s http://127.0.0.1:8181/props
curl -s http://127.0.0.1:8181/tokenize -H "Content-Type: application/json" \
  -d '{"content": "hello", "with_pieces": true}'
curl -s http://127.0.0.1:8181/completion -H "Content-Type: application/json" \
  -d '{"prompt": "hello", "n_predict": 16}'
```

Slot lifecycle, save/restore/erase, prompt-cache visibility, cancellation metadata, router-mode cache listing, and native `POST /models/unload` remain unsupported.

## Fail-closed routes

Registered for client compatibility but **typed-unsupported** — each returns a stable JSON error envelope rather than output.

| Method | Path(s) | Error |
|---|---|---|
| POST | `/v1/messages` | `unsupported_messages` (Anthropic Messages API) |
| POST | `/infill` | `unsupported_llama_server_infill` |
| POST | `/models/unload` | `unsupported_llama_server_models_unload` |
| POST | `/props`, `/slots` | Unsupported — these are GET-only |

Multimodal chat content outside the supported Bonsai 27B single-image path is rejected with `unsupported_multimodal_content`.

## Local product APIs

These complement the generation API. Coding, Changes, MCP, Workspace, watched folders (`/api/folders*`), and LAN-sharing control (`/api/runtime/lan-sharing`) retain their own local-authority checks — a loopback listener plus a local-UI or same-origin request; a server API key alone does not enable them remotely.

| Surface | Routes | Guide |
|---|---|---|
| Code sessions | `/api/agent/coding/sessions`, per-session messages, events, control, approvals, project settings, preview, and deletion; `POST /api/agent/coding/folders` | [[Code in Chat]] and [HTTP contract](https://github.com/timtoole02/Camelid/blob/main/docs/AGENTIC_CODING.md#http-interface) |
| Reviewed file changes | `GET/POST /api/changes`; per-review fetch, decision, Undo, and deletion | [Changes API](https://github.com/timtoole02/Camelid/blob/main/docs/OUTPUTS_AND_CHANGES.md#scope-and-storage) |
| Connected MCP tools | `/api/mcp/connections` and `/api/mcp/calls`, including connect/disconnect, discovery tests, and single-use decisions | [MCP API](https://github.com/timtoole02/Camelid/blob/main/docs/MCP.md#local-api) |
| Voice dictation | `GET /api/speech/status`, `POST /api/speech/install`, `POST /api/speech/transcribe` | [Voice input](https://github.com/timtoole02/Camelid/blob/main/docs/voice-input.md#api) |
| Public-web research | `POST /api/web/research` | [Web Auto configuration](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md#optional-github-quota-credential-for-web-auto) |

Speech transcription accepts a raw mono PCM16 WAV body (`audio/wav`), 8–96 kHz and 0.2–30 seconds, and returns `{ "text": "..." }`. It is a separate Rust speech pipeline, not multimodal audio input to Chat Completions. The restricted LAN surface permits authenticated speech status and transcription; install the speech model on the host's full interface.

## Authentication

Anonymous loopback serving is the default. A non-loopback listener requires a key plus TLS, unless each missing protection is explicitly acknowledged. Clients send `Authorization: Bearer <key>` or `X-API-Key: <key>`. Health and embedded UI assets remain public; protected APIs require the key.

On an **unauthenticated** listener, state-changing browser requests must come from the server's own origin (an IP literal or `localhost` — hostnames are refused as a DNS-rebinding defense) or an origin listed with `--cors-origin` / `CAMELID_CORS_ORIGINS`. Clients that send no `Origin` header, such as `curl`, still work; requests carrying a valid API key use the normal authenticated policy.

The browser UI saves an entered key in that browser and injects it only for the configured API origin. For production TLS, private LAN Chat, Tailscale, CORS, and request ceilings, see [[Configuration & Deployment]] and [[Remote Chat]]. `--lan-chat-only` deliberately exposes a smaller route set than this page describes.

---

Next: [[Interfaces]] · [[Configuration & Deployment]] · [[Reproducing Parity Audits]]
