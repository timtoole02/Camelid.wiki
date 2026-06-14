# Architecture

> A map of Camelid's module boundaries and the request → inference path, drawn from [`ARCHITECTURE.md`](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/ARCHITECTURE.md) and the recon notes under [`docs/recon/`](https://github.com/timtoole02/Camelid/tree/main/docs/recon). These are design/recon notes — for support truth, use [[Compatibility & Evidence]].

**Contents**
- [One static binary](#one-static-binary)
- [Module boundaries](#module-boundaries)
- [The inference flow](#the-inference-flow)
- [KV-cache, RoPE & attention](#kv-cache-rope--attention)
- [Apple Silicon Metal path](#apple-silicon-metal-path)
- [Distributed layer sharding](#distributed-layer-sharding)
- [Recon notes](#recon-notes)

## One static binary

Camelid ships as a single static Rust binary — the GGUF loader, tokenizer, CPU kernels, Metal GPU path, OpenAI-style API, and the embedded web UI all live in this repo. No Python, no separate server. The design is **CPU/reference-first**, with acceleration kept pluggable behind parity guardrails.

## Module boundaries

From `docs/architecture/ARCHITECTURE.md` (`src/` layout):

| Module | Responsibility |
|---|---|
| `gguf/` | Parse GGUF magic/version, metadata key/values, tensor descriptors (name, shape, dtype, offset). Independent of transformer semantics; avoids eager tensor copies. |
| `tokenizer/` | GGUF-metadata-backed tokenizers (LLaMA/SPM, Llama 3 BPE, qwen2 BPE, gemma4 markers). Unsupported types fail clearly. |
| `tensor/` (`cpu.rs`, `quant.rs`) | CPU tensor primitives, dtype/byte-size validation, quantization recognition and dequant. |
| `model/` (`llama.rs`, `gemma4`, `qwen3`) | Detect `general.architecture`, parse hparams, validate required tensors, bind tensors to typed decoder structures. Tied `output.weight` → `token_embd.weight` when absent. |
| `inference/` (`engine.rs`, `kv_cache.rs`) | Owns model sessions + generation orchestration: prefill, single-token decode, KV cache. |
| `sampling/` | Independent of model execution: greedy, seed, temperature, top-k/top-p, presence/frequency penalties, logit bias, stop sequences. |
| `api/` (`openai.rs`, `routes.rs`) | OpenAI-style + health/discovery HTTP surface; typed unsupported errors. See [[API Reference]]. |
| `bin/camelid.rs` | The `camelid` CLI/binary (subcommands: `pull`, `serve`, `inspect`, `verify-receipt`, …). |

> [!NOTE]
> Naming: some module/package identifiers in the recon notes are written generically, but the **current crate, binary, and commands are all `camelid`** (`Cargo.toml`). The legacy `backendinference` name is forbidden by public-scrub CI ([D2](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/DECISIONS.md)).

## The inference flow

The request/inference path for a supported row:

```mermaid
flowchart TD
    A[HTTP request<br/>/v1/chat/completions] --> B{Model loaded &<br/>contract-supported?}
    B -- no --> X[Typed unsupported / not-ready error<br/>fail closed]
    B -- yes --> C[Render chat template<br/>per-row renderer]
    C --> D[Tokenize prompt<br/>GGUF-backed tokenizer]
    D --> E[Prefill<br/>embed → per-layer attn+FFN → KV write]
    E --> F[Decode one token<br/>forward over prior+current KV]
    F --> G[Sampler<br/>greedy / temp / top-k / top-p]
    G --> H{Stop?<br/>EOS / max_tokens / stop seq}
    H -- no --> F
    H -- yes --> I[Detokenize]
    I --> J[Return JSON<br/>or SSE stream]
    F -. opt-in .-> R[Seal parity receipt<br/>greedy runs only]
```

The narrow vertical slice is intentional: GGUF parse → metadata over HTTP → request validation → honest non-streaming or SSE output once a supported dense GGUF + tokenizer are loaded. Generation endpoints return typed errors rather than fake output when the row is unsupported.

## KV-cache, RoPE & attention

Drawn from `docs/recon/INFERENCE_RECON.md`, `ATTENTION_CHECKPOINTS.md`, and `TENSOR_RECON.md`:

- **KV-cache** (`inference/kv_cache.rs`): per-layer key/value cache planned at session start; decode attends over prior + current positions (causal). Gemma 4 adds **cross-layer KV sharing** and a sliding/global per-layer pattern (the GGUF `sliding_window_pattern` is authoritative; E2B is 4:1).
- **RoPE**: required architecture metadata includes RoPE base/settings. Two pairings exist and matter — **NEOX vs interleaved** rotary pairing (llama GGUFs are permuted, Qwen's are not; invisible at position 0). Llama 3.2 1B's 2048-context pack only passed after Camelid interpreted GGUF `rope_freqs.weight` as llama.cpp-style **frequency factors**. Gemma 4 uses **dual-θ RoPE**.
- **Attention**: GQA (grouped-query) with explicit KV-head counts; **QK-norm** where the architecture requires it (Qwen3, Gemma 4). Gemma 4 also has per-layer FFN widths, per-layer-type dims, GeGLU, and Per-Layer-Embeddings.
- **Output projection**: the token-major `output.weight` interpretation is a **protected correctness guardrail** (validated by `scripts/check-output-projection-layout.mjs` — see [[Reproducing Parity Audits]]).

## Apple Silicon Metal path

A Metal-resident pipeline (GPU prefill, GPU decode with on-GPU greedy sampling) is auto-selected when a Metal device is present, with CPU fallback otherwise. On Apple Silicon the server maps Q8_0 weights for the GPU to read **in place** rather than reading-and-copying, so reloads are quick and peak memory stays lower. Measured head-to-head against llama.cpp and MLX-LM in [`BENCHMARKS.md`](https://github.com/timtoole02/Camelid/blob/main/docs/benchmarks/BENCHMARKS.md) (wins, ties, and losses all stated).

## Distributed layer sharding

For rows too large for one 16 GB host (Gemma 4 12B, 26B-A4B), `gemma4-master`/`gemma4-worker` split one row across two machines over TCP — a versioned handshake, per-packet checksums, and a shared-KV-split guard. Distributed greedy output is asserted **token-identical** to single-node (`tests/gemma4_distributed_parity.rs`). This is layer sharding for memory headroom — **never** shared memory or a throughput win. Setup: [`docs/gemma4-two-mac-cluster.md`](https://github.com/timtoole02/Camelid/blob/main/docs/gemma4-two-mac-cluster.md).

## Recon notes

Working notes (not support ledgers) — when a note and a public source differ, `COMPATIBILITY.md`/`STATUS.md` win:

- [INFERENCE_RECON.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/INFERENCE_RECON.md) · [TENSOR_RECON.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/TENSOR_RECON.md) · [TOKENIZER_RECON.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/TOKENIZER_RECON.md)
- [SAMPLING_API_RECON.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/SAMPLING_API_RECON.md) · [ATTENTION_CHECKPOINTS.md](https://github.com/timtoole02/Camelid/blob/main/docs/recon/ATTENTION_CHECKPOINTS.md)
- [SPECULATIVE_DECODE.md](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/SPECULATIVE_DECODE.md) · [SAFETENSORS_PLAN.md](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/SAFETENSORS_PLAN.md)

---

Next: [[API Reference]] · [[Reproducing Parity Audits]]
