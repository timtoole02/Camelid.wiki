# Configuration & Deployment

> Serve flags and their environment aliases, GPU and KV-cache controls, authentication, TLS, CORS, resource limits, and the fabric proxy. Source of truth: [`docs/CONFIGURATION.md`](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md).

**Contents**

- [Starting the server](#starting-the-server)
- [Core serve flags](#core-serve-flags)
- [Execution and acceleration](#execution-and-acceleration)
- [Serving beyond loopback](#serving-beyond-loopback)
- [TLS](#tls)
- [CORS](#cors)
- [Resource limits](#resource-limits)
- [Fabric proxy](#fabric-proxy)
- [CUDA batching and model residency](#cuda-batching-and-model-residency)
- [Speculative decoding](#speculative-decoding)

## Starting the server

```bash
camelid serve --addr 127.0.0.1:8181
```

Appliance style, loading a model immediately and applying the default `auto` execution profile for the host:

```bash
camelid serve --model /path/to/model.gguf
```

Nearly every flag has a `CAMELID_*` environment alias, so the same configuration works from a shell, a service manager, or the desktop sidecar.

## Core serve flags

| Flag | Environment | Default | Purpose |
|---|---|---|---|
| `--addr` | `CAMELID_ADDR` | `127.0.0.1:8181` | Bind address |
| `--model` | `CAMELID_MODEL` | — | Load a GGUF at startup |
| `--models-dir` | `CAMELID_MODELS_DIR` | `<exe dir>/models` or `./models` | Directory the Models page scans and downloads into |
| `--threads` | `CAMELID_THREADS` | auto | Rayon worker threads |
| `--no-open` | `CAMELID_NO_OPEN` | `false` | Do not open the browser UI at startup |
| `--kv-quant` | `CAMELID_KV_QUANT` | `f16` | KV cache format: `f16`, `q8_0` (≈50% memory saved), `q4_0` (≈75%) |
| `--enable-thinking` | `CAMELID_ENABLE_THINKING` | `false` | Default thinking mode on for Qwen3/Gemma 4 chat requests that do not set it |
| `--deterministic` | `CAMELID_DETERMINISTIC` | `false` | Pin the forward pass to the order-stable CPU path |
| — | `CAMELID_PROFILE` | `auto` | Planner behavior: `safe`, `auto`, `experimental`, `debug` |

> [!NOTE]
> `--enable-thinking` is opt-in and **not parity-locked**. Thinking mode is supported as a leading-trace lane; the parity-locked exact-row mode is thinking-**disabled**. A client that sends `camelid_enable_thinking` explicitly always overrides this default.

> [!NOTE]
> `--deterministic` forces the whole Metal/GPU fast stack off so the supported TinyLlama Q8_0 lane is bit-exact and reduction-order-stable across runs. It is slower than the default GPU path, and reduction order follows the llama.cpp reference Q8_0 layout (decision D9).

## Execution and acceleration

| Flag | Environment | Default | Purpose |
|---|---|---|---|
| `--gpu` | `CAMELID_GPU` | `auto` | `auto` uses the GPU when a CUDA device is present, `on` forces it, `off` pins the CPU reference path |
| `--metal-linear` | `CAMELID_METAL_LINEAR` | `false` | Experimental Metal dense linear-row path (macOS) |
| `--metal-q8` | `CAMELID_METAL_Q8` | `false` | Experimental Metal Q8_0 encoded row-dot path (macOS) |
| `--log-acceleration` | — | `true` | Log acceleration/runtime discovery at startup |

`--gpu on|off` overrides the environment seed, and the Settings toggle in the UI can still flip GPU state live after startup. `--gpu` mainly seeds headless and agent runs that have no UI.

**Ghost-MoE** (Gemma 4 MoE only) serves routed experts from a paged `.cghost` artifact:

| Flag | Environment | Default |
|---|---|---|
| `--cghost <path>` | `CAMELID_GEMMA4_GHOST_CGHOST` | — |
| `--expert-cache-mib` | `CAMELID_GEMMA4_GHOST_CACHE_MIB` | `1024` |
| `--ghost-strict-cache` | `CAMELID_GEMMA4_GHOST_STRICT_CACHE` | `false` |

`--ghost-strict-cache` bypasses the OS page cache for `.cghost` reads, enforcing a stricter memory ceiling at the cost of buffered reuse. Buffered positioned reads are the default. See [`docs/runtime/ghost-mode.md`](https://github.com/timtoole02/Camelid/blob/main/docs/runtime/ghost-mode.md).

To confirm which lane a request actually used, read `execution_plan` from `/api/capabilities`.

## Serving beyond loopback

A non-loopback listener needs both authentication and encrypted transport, unless each missing protection is explicitly acknowledged. A key alone does not enable a cleartext remote listener.

```bash
camelid serve \
  --addr 0.0.0.0:8443 \
  --api-key-file ./camelid-api.key \
  --tls-cert ./server-cert-chain \
  --tls-key ./server-private-key
```

Prefer a key file to a literal command-line secret. Clients send `Authorization: Bearer <key>` or `X-API-Key: <key>`. Health and embedded UI assets remain public; protected APIs, including `/metrics`, require the key.

The browser UI stores an entered key in that browser and sends it only to the configured API origin. A fresh browser opens the Settings credential field; a wrong key remains there for correction.

`--allow-cleartext-remote` acknowledges an unencrypted listener; `--allow-unauthenticated-remote` independently acknowledges a listener without a key. Neither adds protection. A reverse proxy terminating TLS still needs the cleartext acknowledgement if Camelid itself binds a non-loopback HTTP address.

For a phone or another private device, follow [[Remote Chat]]. Its `--lan-chat-only` mode exposes authenticated Chat and a restricted local-model selector, while refusing administrative, coding, Workspace, and other out-of-scope routes.

## TLS

Direct TLS is optional and needs a PEM certificate chain and private key together:

```bash
camelid serve \
  --addr 0.0.0.0:8443 \
  --api-key-file ./camelid-api.key \
  --tls-cert ./server-cert-chain \
  --tls-key ./server-private-key
```

## CORS

Disabled by default. `--cors-origin` accepts only explicit `http://` or `https://` origins — wildcard and `null` origins are refused.

## Resource limits

Resolved once at startup.

| Limit | Default | Environment |
|---|---:|---|
| `--max-request-body-bytes` | 16 MiB | `CAMELID_MAX_REQUEST_BODY_BYTES` |
| `--max-prompt-tokens` | 131,072 | `CAMELID_MAX_PROMPT_TOKENS` |
| `--max-generation-tokens` | 8,192 | `CAMELID_MAX_GENERATION_TOKENS` |
| `--max-download-bytes` | 64 GiB | `CAMELID_MAX_DOWNLOAD_BYTES` |

## Fabric proxy

Fabric places whole requests across independent inference nodes. It does not split one model across hosts. A loopback example with two already-running local nodes is:

```bash
camelid fabric serve \
  --node a=127.0.0.1:8181 --node b=127.0.0.1:8182 \
  --addr 127.0.0.1:8282
```

The proxy supports SSE streaming and stateless chat, completions, embeddings, and reranking, plus model discovery. Stateful Responses/Conversations are refused because their stored objects belong to an individual node. `fabric run` remains a buffered command and refuses streaming.

Client and node authentication are separate: `--api-key-file` protects clients of the proxy; `--bearer` or `CAMELID_API_KEY` authenticates the proxy to its nodes. `--client-keys` supports separately revocable client keys. Client-facing TLS uses `--tls-cert`/`--tls-key`; node-facing TLS uses `--node-tls-ca`.

Cleartext node connections are limited to loopback by default. A remote node needs CA-pinned TLS or an explicit `--allow-cleartext-node-transport` acknowledgement. That is separate from the proxy listener's `--allow-cleartext-remote` policy.

Use `--nodes-file` for a reloadable node list. Placement and foreign-backend limits, comparison, model aliases, failover, and transport examples are in the [Fabric configuration guide](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md#fabric-proxy-policy).

## CUDA batching and model residency

CUDA multi-sequence batching and two-main-model residency are implemented as explicit opt-ins. Defaults remain one CUDA sequence and one resident main model. CPU/Metal cooperative streaming slots are a separate control.

The recorded Windows gate uses an RTX 4060 Laptop GPU (8 GiB), CUDA/NVRTC 12.9, exact Llama 3.2 1B Q8_0 and Llama 3.2 3B Q5_K_M artifacts, and context capped at 512. It does not establish arbitrary-model, other-GPU, or broader-context support.

Follow the [CUDA batching guide](https://github.com/timtoole02/Camelid/blob/main/docs/CUDA_CONTINUOUS_BATCHING.md) for the complete environment-variable dependency set, runtime-memory and health observability, and rollback. Do not enable only part of its dependency chain.

## Speculative decoding

Default off. A serving optimization only — it makes **no support claim** for any lane, and the greedy output is lossless.

| Flag | Environment | Purpose |
|---|---|---|
| `--spec-decode <mode>` | `CAMELID_SPEC_DECODE` | `ngram` (prompt lookup, no extra weights) or `draft` (a smaller same-tokenizer model drafts) |
| `--spec-draft-model <gguf>` | `CAMELID_SPEC_DRAFT_MODEL` | Required for `draft`; must share the target's exact token mapping |
| `--spec-draft-tokens <n>` | `CAMELID_SPEC_DRAFT_TOKENS` | Draft tokens per round (default 5) |

Proven byte-exact and faster than the default stack on repetitive output, with a CPU-vanilla floor elsewhere. Measured envelope: [`docs/architecture/SPECULATIVE_DECODE.md`](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/SPECULATIVE_DECODE.md).

---

Next: [[API Reference]] · [[Interfaces]] · [[Architecture]]
