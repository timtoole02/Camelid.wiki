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

Anonymous loopback serving is the default and remains the frictionless local experience. **A non-loopback address is refused** unless you either configure a key or explicitly acknowledge an externally protected deployment.

```bash
camelid serve \
  --addr 0.0.0.0:8181 \
  --api-key-file ./camelid-api.key \
  --cors-origin https://chat.example
```

> [!WARNING]
> Prefer `--api-key-file` over `--api-key`. A literal command-line key is visible to other local users through the process list.

Clients authenticate with either header:

```bash
curl -s http://host:8181/v1/models -H "Authorization: Bearer $KEY"
curl -s http://host:8181/v1/models -H "X-API-Key: $KEY"
```

Health checks and embedded same-origin UI assets stay public. All API routes, including `/metrics`, require the key.

> [!IMPORTANT]
> **The bundled browser UI does not persist or inject the server API key.** For an authenticated remote deployment, use an API client or put an authenticating reverse proxy in front. `--allow-unauthenticated-remote` exists for deployments already protected by something else — it disables the guard, it does not add protection.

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

`camelid fabric serve` fronts several independent nodes behind one address:

```bash
camelid fabric serve \
  --node a=host-a --node b=host-b \
  --addr 127.0.0.1:8282
```

Defaults to `127.0.0.1:8282` and, like `serve`, refuses a non-loopback address unless acknowledged with `--allow-unauthenticated-remote` (or `CAMELID_ALLOW_UNAUTHENTICATED_REMOTE`).

Two limits are worth knowing before deploying it:

- **The proxy authenticates no client.** It has no key of its own. The acknowledgement flag is the only way to bind it to a routable address, and it belongs only behind something that does authenticate.
- **`--bearer` (or `CAMELID_API_KEY`) is the token the proxy presents to its nodes** — same as `fabric status|route|run`. A node started with `--api-key` needs it: `/v1/health` is exempt from that node's auth, so without a token the node *observes as ready* and then answers every forwarded request with 401. That failure mode is silent until traffic flows, so set the bearer.

Request bodies are bounded at the same 16 MiB default a node uses, and streaming requests are refused with 400 rather than half-supported.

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
