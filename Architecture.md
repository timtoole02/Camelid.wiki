# Architecture

> A map of Camelid's module boundaries, its execution lanes, and the request → inference path. Drawn from [`ARCHITECTURE.md`](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/ARCHITECTURE.md), the recon notes under [`docs/recon/`](https://github.com/timtoole02/Camelid/tree/main/docs/recon), and the current `src/` tree. These are design notes — for support truth, use [[Compatibility & Evidence]].

**Contents**

- [One binary](#one-binary)
- [Module map](#module-map)
- [The inference flow](#the-inference-flow)
- [Execution lanes](#execution-lanes)
- [KV-cache, RoPE & attention](#kv-cache-rope--attention)
- [Scaling beyond one host](#scaling-beyond-one-host)
- [Speculative decoding](#speculative-decoding)
- [Recon notes](#recon-notes)

## One binary

Camelid ships as a single Rust binary. The GGUF loader, tokenizer, CPU kernels, Metal and CUDA paths, the OpenAI-compatible API, the agent loop, and the embedded web UI all live in this repository and compile into one executable. No Python, no Node.js at runtime, no separate server process.

The design is **CPU/reference-first**, with exact-row evidence against pinned references. Some explicitly experimental or runnable lanes disclose output variance; their runtime availability is not a parity or support claim.

## Module map

Selected modules from `src/`, grouped by responsibility.

| Area | Modules | Responsibility |
|---|---|---|
| **Model loading** | `gguf/` (`reader.rs`), `model.rs`, `model_source.rs`, `wire_mmap.rs` | Parse GGUF magic/version, metadata, tensor descriptors; detect `general.architecture`; validate required tensors and bind them to typed decoder structures. Avoids eager tensor copies; maps wire bytes where the lane allows it. |
| **Tokenizer** | `tokenizer/` | GGUF-metadata-backed tokenizers — LLaMA/SPM, Llama 3 BPE, qwen2 BPE, Gemma markers. Unsupported types fail clearly. |
| **Tensors & quantization** | `tensor/` (`wire_dequant.rs`, `kv_quant.rs`), `x86_amx_q8.c` | CPU tensor primitives, dtype/byte-size validation, quantization recognition and dequant, KV-cache quantization, and hand-tuned x86 kernels. |
| **Inference** | `inference.rs`, `inference/` (`kv_cache.rs`, `kv_f16.rs`, `kv_pool.rs`, `rope.rs`, `q8_runtime.rs`, `attn_f32_dot.rs`, `cpu_neon.rs`) | Model sessions and generation orchestration: prefill, decode, KV cache, RoPE, attention, and the per-architecture forward passes. |
| **GPU lanes** | `metal.rs`, `inference/metal_resident.rs`, `cuda.rs`, `cuda_resident/`, `cuda_vram.rs`, `cuda_parity.rs`, `offload.rs` | Metal and CUDA resident engines, VRAM accounting, host-RAM offload splitting, and the parity harnesses that gate each lane. |
| **Execution planning** | `execution_plan.rs`, `capability.rs`, `runtime_config.rs`, `fit.rs` | Choose the safest validated lane for a row on this host, report it through `/api/capabilities`, and answer capacity ("does this fit?") separately from support. |
| **Runnable lane** | `runnable/` (`admit.rs`, `dequant.rs`, `smoke.rs`, `vision.rs`) | Admission control for rows and formats outside the certified set, plus the vision path. |
| **API** | `api/` (`mod.rs`, `responses.rs`, `responses_store.rs`, `workspace.rs`, `metrics.rs`, `engine.rs`, `continuous_batch.rs`, `contract.rs`) | The HTTP surface, Responses/Conversations store, Workspace endpoints, Prometheus metrics, request batching, and the typed support contract. See [[API Reference]]. |
| **Chat & agent** | `chat/` (`agent.rs`, `agent_session.rs`, `tui.rs`, `tools.rs`, `shell_sandbox.rs`, `mcp.rs`, `checkpoint.rs`, `workspace_cli.rs`) | The terminal UI, the approval-gated agent loop, its tool registry and sandbox, MCP integration, and the Workspace CLI client. |
| **Coding and file review** | `chat/coding.rs`, `chat/coding_project.rs`, `api/coding.rs`, `api/changes.rs` | Durable coding sessions, helper activity, approvals, checks, and conflict-aware file Undo. |
| **Speech and web research** | `speech.rs`, `api/speech.rs`, `api/web_research.rs` | Local English dictation and bounded public-web preflight. |
| **Multi-host** | `distributed.rs`, `cluster.rs`, `gemma4_distributed.rs`, `fabric/` | Layer sharding across hosts, and the fabric request-placement proxy. |
| **Ghost-MoE** | `ghost.rs`, `ghost_hot.rs`, `ghost_install.rs` | Paged routed-expert artifacts (`.cghost`) with a bounded persistent working set. |
| **Evidence** | `receipt/`, `verify/`, `quality/`, `telemetry.rs` | Sealed parity receipts, verification commands, quality measurement, and the live telemetry stream. |
| **UI & catalog** | `web_ui.rs`, `catalog.rs`, `model_default.rs`, `hf_browse.rs` | The embedded frontend handler and the curated model catalog. |
| **Entry point** | `main.rs` | The `camelid` CLI: `serve`, `chat`, `pull`, `agent`, `workspace`, `fabric`, `verify`, and the bench/eval subcommands. |

> [!NOTE]
> Naming: some module identifiers in older recon notes are written generically, but the **current crate, binary, and commands are all `camelid`** (`Cargo.toml`). Current Camelid branding is required by public-scrub CI ([D2](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/DECISIONS.md)).

## The inference flow

The request path for a supported row:

```mermaid
flowchart TD
    A[HTTP request<br/>/v1/chat/completions] --> B{Model loaded &<br/>request admitted?}
    B -- no --> X[Typed unsupported / not-ready error<br/>fail closed]
    B -- yes --> C[Render chat template<br/>per-row renderer]
    C --> D[Tokenize prompt<br/>GGUF-backed tokenizer]
    D --> P[Plan execution lane<br/>Metal / CUDA / CPU]
    P --> E[Prefill<br/>embed → per-layer attn+FFN → KV write]
    E --> F[Decode one token<br/>forward over prior+current KV]
    F --> G[Sampler<br/>greedy / temp / top-k / top-p<br/>+ optional grammar constraint]
    G --> H{Stop?<br/>EOS / max_tokens / stop seq}
    H -- no --> F
    H -- yes --> I[Detokenize]
    I --> J[Return JSON<br/>or SSE stream]
    F -. opt-in .-> R[Seal parity receipt<br/>greedy runs only]
```

Generation endpoints return typed errors for blocked rows or unsupported request shapes. Explicitly admitted runnable rows preserve their disclosed validation limits. Structured-output constraints compile *before* generation starts, so an unsupported schema fails closed instead of producing partially-constrained text.

## Execution lanes

A lane is chosen per row, per host, and reported live through `execution_plan` in `/api/capabilities`.

| Lane | Platform | Notes |
|---|---|---|
| **CPU reference** | All | The correctness oracle. Order-stable under `--deterministic`. |
| **CPU accelerated** | x86_64, ARM | AVX2/AVX-512 and NEON kernels, runtime Q8 repack, macOS Accelerate BLAS above a size threshold. Bit-identical to scalar where certified. |
| **Metal resident** | macOS Apple Silicon | GPU prefill and decode with on-GPU greedy sampling. Q8_0 weights are mapped for the GPU to read **in place** rather than read-and-copied, so reloads are quick and peak memory stays lower. Auto-selected when a Metal device is present. |
| **CUDA resident** | Windows / Linux x86_64 | From-scratch NVRTC kernels, no vendored llama.cpp. Weights upload once and cache across requests; single-shot GPU prefill; on-device sampling. Rows too large for VRAM use an automatic VRAM + host-RAM offload split, computing on the GPU with identical math. |

Head-to-head measurements against llama.cpp and MLX-LM — wins, ties, and losses all stated — are in [`BENCHMARKS.md`](https://github.com/timtoole02/Camelid/blob/main/docs/benchmarks/BENCHMARKS.md).

> [!IMPORTANT]
> Contexts beyond a card's VRAM-sized resident KV cap fall back to CPU per-token by design. And a GPU lane's parity evidence is specific to the GPU, driver, and CUDA/Metal version it was recorded on — see [[Compatibility & Evidence]].

CUDA batching and two-main-model residency are now explicit opt-ins with a narrow physical validation envelope. Defaults remain one sequence and one main model. See [runtime controls and evidence limits](https://github.com/timtoole02/Camelid/blob/main/docs/CUDA_CONTINUOUS_BATCHING.md).

## KV-cache, RoPE & attention

From `docs/recon/INFERENCE_RECON.md`, `ATTENTION_CHECKPOINTS.md`, and `TENSOR_RECON.md`:

- **KV-cache** (`inference/kv_cache.rs`, `kv_pool.rs`): per-layer key/value cache planned at session start; decode attends over prior + current positions (causal). Optional `q8_0`/`q4_0` KV quantization trades precision for roughly 50%/75% memory. Gemma 4 adds **cross-layer KV sharing** and a sliding/global per-layer pattern (the GGUF `sliding_window_pattern` is authoritative; E2B is 4:1).
- **RoPE** (`inference/rope.rs`): required architecture metadata includes RoPE base/settings. Two pairings exist and matter — **NEOX vs interleaved** rotary pairing (llama GGUFs are permuted, Qwen's are not; invisible at position 0). Llama 3.2 1B's 2048-context pack only passed after Camelid interpreted GGUF `rope_freqs.weight` as llama.cpp-style **frequency factors**. Gemma 4 uses **dual-θ RoPE**.
- **Attention**: GQA with explicit KV-head counts, and **QK-norm** where the architecture requires it (Qwen3, Gemma 4). Gemma 4 also has per-layer FFN widths, per-layer-type dims, GeGLU, and Per-Layer-Embeddings. The `qwen35` rows run a hybrid gated-delta-net graph rather than plain attention.
- **Output projection**: the token-major `output.weight` interpretation is a **protected correctness guardrail**, validated by `scripts/check-output-projection-layout.mjs` — see [[Reproducing Parity Audits]].

## Scaling beyond one host

Two different mechanisms, often confused:

**Layer sharding (two-Mac distributed).** For the documented distributed Gemma 4 artifacts, `gemma4-master`/`gemma4-worker` split **one model** across two machines over TCP — a versioned handshake, per-packet checksums, and a shared-KV-split guard. Distributed greedy output is asserted token-identical to single-node (`tests/gemma4_distributed_parity.rs`). This buys memory headroom, **never** throughput. Setup: [`docs/gemma4-two-mac-cluster.md`](https://github.com/timtoole02/Camelid/blob/main/docs/gemma4-two-mac-cluster.md).

**Request placement (fabric).** `camelid fabric serve` puts one address in front of **several independent nodes**, each running its own complete model, and forwards whole requests to whichever node serves them. No model is split. See [[Interfaces]] and [[Configuration & Deployment]].

**Ghost-MoE** is a third, single-host approach: repack a MoE model's routed experts into a paged `.cghost` artifact and keep a bounded, persistent expert working set in unified memory, so a 26B MoE row fits one 16 GB Mac. Experimental, with no parity guarantee.

## Speculative decoding

Default-off, lossless greedy speculation in `inference/speculative.rs`, `spec_tree_lossless.rs`, `suffix_decoding.rs`, and `token_recycling.rs`. Two modes: `ngram` (prompt lookup, no extra weights) and `draft` (a smaller same-tokenizer model proposes). Proven byte-exact and faster than the default stack on repetitive output, with a CPU-vanilla floor elsewhere. It is a serving optimization and makes no support claim. Measured envelope: [`docs/architecture/SPECULATIVE_DECODE.md`](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/SPECULATIVE_DECODE.md).

## Recon notes

Working notes, not support ledgers — when a note and a public source differ, `COMPATIBILITY.md`/`STATUS.md` win:

- [INFERENCE_RECON.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/INFERENCE_RECON.md) · [TENSOR_RECON.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/TENSOR_RECON.md) · [TOKENIZER_RECON.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/TOKENIZER_RECON.md)
- [SAMPLING_API_RECON.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/SAMPLING_API_RECON.md) · [ATTENTION_CHECKPOINTS.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/ATTENTION_CHECKPOINTS.md)
- [STRUCTURED_OUTPUTS.md](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/STRUCTURED_OUTPUTS.md) · [EMBEDDINGS.md](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/EMBEDDINGS.md) · [SAFETENSORS_PLAN.md](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/SAFETENSORS_PLAN.md)
- [DECISIONS.md](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/DECISIONS.md) — the architecture decision log

---

Next: [[API Reference]] · [[Reproducing Parity Audits]] · [[Compatibility & Evidence]]
