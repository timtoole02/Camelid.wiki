# Compatibility & Evidence

> How Camelid decides what it may call "supported", what "exact-row support" means, and why *same family / same quant / same tokenizer is not enough*. The authoritative contract is [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md); this page summarizes and links it.

**Contents**

- [The one release question](#the-one-release-question)
- [Posture legend](#posture-legend)
- [The live ledger](#the-live-ledger)
- [Runnable and not-yet-supported rows](#runnable-and-not-yet-supported-rows)
- [What "exact-row support" means](#what-exact-row-support-means)
- [Platform and GPU claims](#platform-and-gpu-claims)
- [The governing rules](#the-governing-rules)
- [Evidence anchors](#evidence-anchors)

> [!WARNING]
> **Evidence boundary.** A claim is only true if it maps to an exact row in [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md). If a statement cannot be reduced to a specific row + quant + checked envelope, Camelid does **not** publish it as product truth — and neither does this wiki. Nothing adjacent inherits support.

## The one release question

`COMPATIBILITY.md` exists to answer a single question: **may Camelid honestly say this exact lane is supported yet?** README copy, `/api/capabilities`, frontend readiness text, and this wiki all mirror that ledger. If any surface sounds broader, it is stale and must be brought back to the ledger.

This page summarizes the current support contract and selected evidence. For any row you actually depend on, read its entry in `COMPATIBILITY.md` — the qualifiers are the point.

## Posture legend

| Dot | Label | Definition |
|---|---|---|
| 🟢 | **Supported** | The exact model file, tokenizer path, quantization, API surface, and evidence bundle are all in place. |
| 🟡 | **Acceptance target** | Camelid has *chosen* the next exact lane to prove — runtime support does not exist yet. |
| 🟠 | **Runnable with numerical variance** | Admitted for local chat with disclosed reference-output differences; not Verified/Supported, with no inherited tools or broader-context claim. |
| ⚪ | **Evidence-only / active validation** | The row has useful artifacts, but they do not promote it or any neighbor. |
| ⚫ | **Groundwork / fail-closed** | Implementation or recon pieces exist, but the product must still say *not supported*. |

Support labels are further graded. The ones you will see most:

- **Verified support (bounded)** — parity, API/WebUI, template shapes, RSS/perf, *and* checked context packs. The strongest claim.
- **Supported exact-row smoke** — greedy parity vs the pinned reference plus API smoke, without the full bounded-context and perf battery.
- **GPU-resident parity-certified exact-row smoke** — the above, established on a named GPU lane with raw greedy decode.

## The live ledger

Read each row literally: the claim is bounded to its checked envelope and nothing wider.

### Llama family

| Posture | Exact row | Claim | Checked context |
|---|---|---|---|
| 🟢 | **TinyLlama 1.1B Chat Q8_0** | Runtime admission label retained; **full current-gate support on hold** pending a tokenizer-reference refresh (see below). Earlier llama.cpp parity, context, API/WebUI, and RSS/perf receipts are historical. | 512 (historical) |
| 🟢 | Llama 3.2 1B Instruct Q8_0 | Verified support (bounded) — compact/broader parity, metadata-Jinja row template, unique-chat RSS/perf. | 512 / 1024 / 2048 / 4096 / 8192 |
| 🟢 | Llama 3.2 1B Instruct IQ4_XS | Exact-row smoke, GPU-resident/CPU raw-completion parity **only**. First i-quant row. | — |
| 🟢 | Llama 3.2 1B Instruct Q4_K_M | GPU-resident parity-certified exact-row smoke (raw greedy decode). | — |
| 🟢 | Llama 3.2 3B Instruct Q8_0 | Exact-row smoke anchored to the canonical GGUF (sha256 `f34112a1…`) — anchored raw-decode context ladder. | 512 → 8192 (raw-decode) |
| 🟢 | Llama 3.2 3B Instruct Q4_K_M | GPU-resident parity-certified exact-row smoke (mixed Q4_K + Q6_K). | — |
| 🟢 | Llama 3.2 3B Instruct Q5_K_M | GPU-resident parity-certified exact-row smoke (mixed Q5_K + Q6_K). | — |
| 🟢 | Llama 3 8B Instruct Q8_0 | Verified support (bounded) — compact + broader parity, API/WebUI, bounded memory, template shapes. | 512 / 1024 / 2048 |
| 🟢 | Mistral 7B Instruct v0.3 Q8_0 | Supported exact-row smoke — tokenizer/template, 50-token parity, GPU-vs-CPU greedy parity. | 512 / 1024 / 2048 + checked 4096 / 8192 |

**TinyLlama tokenizer change (2026-10-03).** The exact TinyLlama GGUF has flat token scores, so Camelid now merges by its recorded merge ranks and checks prompt tokens against the model's own SentencePiece `tokenizer.model` rather than the pinned llama.cpp tokenizer. Prompt token IDs can therefore differ from llama.cpp by design. The full gate — tokenizer/template, generation parity, 512-context, API/WebUI/SSE, CPU/GPU determinism, and RSS/perf — must be re-run against that reference before full support is asserted again. See the [refresh checklist](https://github.com/timtoole02/Camelid/blob/main/docs/reference/STATUS.md#tinyllama-11b-chat-q8_0) and the [corrected-tokenizer evidence](https://github.com/timtoole02/Camelid/blob/main/qa/evidence-bundles/spm-flat-scores-20261002/README.md).

### Qwen family

| Posture | Exact row | Claim | Notes |
|---|---|---|---|
| 🟢 | Qwen3 0.6B Q8_0 | Supported exact-row smoke (ChatML, thinking **disabled**) | Explicit head_dim path |
| 🟢 | Qwen3 1.7B Q8_0 | Supported exact-row smoke (ChatML, thinking **disabled**); GPU-resident decode + prefill, validated to a 15,373-token single-shot prefill | Thinking mode available **opt-in** as a leading-trace lane, 26–205 token envelope |
| 🟢 | Qwen3 4B Q8_0 | Supported exact-row smoke (ChatML, thinking **disabled**) | The pinned row for agent-mode evidence |
| 🟢 | Qwen3 4B Q4_K_M | GPU-resident parity-certified exact-row smoke | First Q4_K_M row on Camelid |
| 🟢 | Qwen3 8B Q8_0 | Supported exact-row smoke (ChatML, thinking **disabled**) | First Qwen3 row with untied output projection |
| 🟢 | Ornith 1.0 9B Q8_0 | Supported exact-row smoke on the runnable serve lane; `tool_capable` | 427 `qwen35` hybrid gated-delta-net tensors |
| 🟢 | Ornith 1.0 9B Q4_K_M | Supported exact-row smoke, fully GPU-resident CUDA; Metal admits Q4_K/Q6_K by default | In-house requant |
| 🟢 | Ornith 1.0 9B Q3_K_M | Supported exact-row smoke, fully GPU-resident at 16K context | In-house imatrix requant |

### Gemma family

| Posture | Exact row | Claim |
|---|---|---|
| 🟢 | Gemma 3 1B-It Q8_0 | Supported exact-row smoke on the Metal GPU-resident serve lane, which is the **default** lane for this row on a Metal host |
| 🟢 | Gemma 4 E2B-It Q8_0 | Supported exact-row smoke — five-prompt greedy parity vs pinned llama.cpp `5d56eff` on **CPU and Metal GPU-resident**, reference-exact template shapes, API/streaming smoke |
| 🟢 | Gemma 4 E4B-It Q8_0 | As E2B-It; checked 512/1024/2048/4096/8192 context packs are promoted for these two exact Q8_0 rows only. |
| 🟢 | DiffusionGemma 26B-A4B-It Q4_K_M | Supported (experimental) via the dedicated `camelid diffusion-gemma-chat` lane, CPU-pure build only |
| ⚪ | Gemma 4 12B-It Q8_0 | Active validation, two-Mac distributed lane **only** — not promoted to support |
| ⚪ | Gemma 4 26B-A4B-It QAT Q4_0 | Distributed active-validation evidence; also available on one tested 16 GB M4 through opt-in Ghost-MoE, experimental with no parity guarantee. |
| ⚪ | Gemma 4 12B-It QAT Q4_0 | Single tested 16 GB M4 Metal lane; validation pending. Distinct from the Q8_0 distributed artifact. |

### PrismML Bonsai (original generation)

All seven rows are supported exact-row chat smoke on **macOS Apple Silicon Metal and Windows x86_64 CUDA**. These are separate artifacts from Bonsai 2 below; neither generation's evidence transfers to the other.

| Posture | Exact row | Notes |
|---|---|---|
| 🟢 | Bonsai 4B Q1_0 · Ternary Bonsai 4B Q2_0 · Ternary Bonsai 4B PQ2_0 | `qwen3` dense graph |
| 🟢 | Bonsai 8B Q1_0 · Ternary Bonsai 8B Q2_0 | `qwen3` dense graph |
| 🟢 | Bonsai 27B Q1_0 · Ternary Bonsai 27B Q2_0 | `qwen35` hybrid graph; text **and single-image** Chat Completions/WebUI smoke with the hash-pinned Q8_0 projector |

### PrismML Bonsai 2

All four official publisher packs are supported on **Windows x86_64 CPU and CUDA only** (qualified 2026-10-16), each paired with its own hash-pinned Q8_0 vision projector.

| Posture | Exact row | Notes |
|---|---|---|
| 🟢 | Bonsai 2 2B · 4B · 9B · 27B PTQ1_0 | `qwen35` packed ternary graph. Text, one PNG/JPEG image per request, request sampling, function-tool round trips, and 1,044-token context recall pass through the production API/GUI on the native server harness. Opt-in 2B draft decoding matched ordinary greedy and seeded outputs in the recorded 32-token checks. |
| ⚪ | Same rows on Apple Silicon (Metal or CPU) | Not qualified. A Windows result does not certify the Metal backend. |
| ⚪ | Context beyond the checked 1,044-token recall | Not qualified. The advertised 262K model-native context is not a Camelid claim. |

The CUDA evidence was recorded on one RTX 3060 Laptop GPU (6 GiB) with 16 GB host RAM; 27B streams selected packed weights from host memory on that card. Installed-app (Tauri) execution is a separate check. The current receipt is the [Q8 CUDA manifest](https://github.com/timtoole02/Camelid/blob/main/qa/bonsai2/cuda-q8/manifest.json); [`qa/bonsai2/cuda/`](https://github.com/timtoole02/Camelid/tree/main/qa/bonsai2/cuda) and the [CPU manifest](https://github.com/timtoole02/Camelid/blob/main/qa/bonsai2/manifest.json) are historical. Details: [docs/BONSAI2.md](https://github.com/timtoole02/Camelid/blob/main/docs/BONSAI2.md).

### Other

| Posture | Row | Status |
|---|---|---|
| 🟢 | LFM2.5-2.6B Q8_0 | Supported exact-row chat smoke on Windows x86_64 runnable CPU and one tested Apple M4 / macOS 26.5 arm64 resident-Metal lane. Exact 512-token prompt + 8-token oracle and API/WebUI/SSE smoke; raw completions, tools, context above 512, CUDA, and other Apple hardware remain unclaimed. |
| 🟢 | Phi-3-mini-4k-instruct Q8_0 | Supported exact-row smoke on Windows x86_64 CPU-reference prefill/decode only; exact five-token oracle and API readiness. No bounded context, tools, performance, macOS, or Linux claim. |
| 🟢 | Nomic Embed Text v1.5 Q8_0 | Exact CPU embedding/reranking row; optional Workspace semantic retrieval. No generic encoder, cross-encoder, or GPU claim. |
| ⚪ | Mixtral-8x7B-Instruct-v0.1 Q8_0 | Active validation — bounded one-token MoE evidence only; later-generation divergence and a continuation HTTP hang remain unresolved |

## Runnable and not-yet-supported rows

| Posture | Row(s) | Boundary |
|---|---|---|
| Verified runnable | Gemma 2 9B-It Q8_0, exact hash-pinned lowercase filename | Tokenizer/template, load, six short greedy oracle probes, and guarded API/WebUI checks pass. Supported promotion still needs bounded context, broader performance, and portability. |
| 🟠 Runnable with numerical variance | LFM2.5 1.2B Thinking Q8_0; Gemma 3 4B-It Q8_0; Llama 3.1 8B Instruct Q8_0; Qwen 2.5 0.5B/1.5B Instruct Q8_0; Qwen 3.5 4B/9B Q8_0; DeepSeek R1 Distill Qwen 1.5B Q8_0; Aya Expanse 8B Q4_K_M | Nine hash-pinned Phase 2 rows use the normal download/load/chat path with an amber warning. At least one strict greedy probe differs from the reference; Verified/Supported, tools, and broader-context claims remain held. |
| ⚪ Validation pending / hold | Mistral Nemo Instruct 2407 Q4_K_M; Qwen3 14B Q4_K_M; DeepSeek R1 0528 Qwen3 8B Q4_K_M | Downloadable but not supported. Row-specific cross-backend divergence, missing external oracle, or template/tool-renderer gaps remain. |
| ⚪ Groundwork | BitNet b1.58 2B 4T I2_S; BitNet Embedding 0.6B/270M I2_S | Canonical I2_S graph execution and CPU/Metal/CUDA projections exist; exact reference parity and bounded-context/vector receipts remain outstanding. No support for separately permuted BitNet.cpp TL files is implied. |
| 🟡 Acceptance target | Qwen2.5-7B-Instruct Q8_0 | Planned exact row; no family-wide promotion. |
| ⚫ Blocked | Gemma 4 26B-A4B Q8_0 / 31B and unsupported MTP paths | Memory-envelope or named acceptance blockers; other quantizations and experimental runtime work do not remove these boundaries. |
| ⚫ Unsupported request shapes | Remote image URLs, multiple images, vision-plus-tools, audio/video in Chat Completions | Typed errors. Voice dictation is a separate speech API; see [[Chat Features]]. |

Catalog availability, capacity, runtime admission, and verified support are separate questions. Read the exact row and inspect the installed build's `/api/capabilities` rather than inferring support from a download, architecture name, or green load operation. [[Model Catalog]] links the current files and setup instructions.

## What "exact-row support" means

A "row" is **one exact GGUF at one quantization**, identified down to family, size, Instruct/Chat variant, tokenizer path, quant, and the checked smoke/parity/context envelope. Support is granted to *that artifact*, not to the model "kind". Several rows are additionally pinned to a specific sha256, because a re-upload of the "same" model is a different artifact.

> [!WARNING]
> **Same family / quant / tokenizer is not enough.** Support does not spread across nearby sizes, neighboring quantizations, matching tokenizers, API surfaces, frontend states, GPUs, or context buckets. Concretely:
> - A 1B row does not promote a 3B or 8B row.
> - A Q8_0 row does not promote its own Q4_K_M requant.
> - Metadata parsing does not imply tokenizer parity.
> - Tokenizer parity does not imply generation support.
> - Tensor loading does not imply safe execution.
> - A first-token artifact does not promote longer-context correctness.
> - A benchmark does not promote portability or production-readiness.
> - A CPU claim does not promote the GPU lane, and one GPU does not promote another.

## Platform and GPU claims

An engine archive or successful CI build proves packaging or compilation, not every model on that platform. Match a claim to its recorded host, exact artifact hash, execution plan, prompt/output envelope, and comparator revision.

The LFM2.5 receipt is specific to Windows x86_64 runnable CPU and one Apple M4 / macOS 26.5 resident-Metal host. The Phi-3 receipt is Windows CPU-reference only. The CUDA batching/residency gate is separate: an RTX 4060 Laptop GPU (8 GiB), CUDA/NVRTC 12.9, two named Llama artifacts, and context capped at 512. Bonsai 2 CUDA evidence names an RTX 3060 Laptop GPU (6 GiB) with CUDA 12.9. Earlier CUDA row evidence may name a different GPU and cannot be carried across devices automatically.

Comparators also vary: Windows receipts often pin llama.cpp `acd79d603` (b9632), while earlier Gemma/Qwen bundles use `5d56eff`. A result against another build is a fresh comparison, not a reproduction of the original bundle. Follow the exact manifest for each claim.

## The governing rules

Three rules keep every surface honest:

- **Support rule** — nothing adjacent inherits support across model size, quantization, tokenizer lane, API surface, platform, or frontend state.
- **Credit rule** — visible **llama.cpp / ggml** acknowledgement and the MIT notice remain part of every parity-backed release claim. See [[Contributing & Validation]] and the footer of every page.
- **Capacity rule** — the model-fit advisor is a *capacity* signal (can this host load and run a row), reported separately from support. A "fits" verdict never implies parity, validation, or support; it does not appear in `model_compatibility` and cannot promote any row.

## Evidence anchors

Supported claims trace to committed evidence, including bundles under [`qa/evidence-bundles/`](https://github.com/timtoole02/Camelid/tree/main/qa/evidence-bundles), and row-specific qualification receipts under [`qa/model-qualification/`](https://github.com/timtoole02/Camelid/tree/main/qa/model-qualification). Bundle formats differ; inspect the manifest, capability snapshot, parity output, and checksums where provided.

The canonical index of durable anchors is maintained in exactly one place so it cannot drift: [`STATUS.md` → Durable evidence anchors](https://github.com/timtoole02/Camelid/blob/main/docs/reference/STATUS.md#durable-evidence-anchors).

Recent exact-row anchors:

- [LFM2.5 Windows CPU promotion](https://github.com/timtoole02/Camelid/tree/main/qa/evidence-bundles/lfm2-2.6b-q8-phase1-promotion-20260810) and [tested M4 Metal receipt](https://github.com/timtoole02/Camelid/tree/main/qa/evidence-bundles/lfm2-2.6b-q8-macos-metal-20260810-head-d31e5cb0).
- [Phi-3 Windows CPU qualification](https://github.com/timtoole02/Camelid/blob/main/qa/model-qualification/phi3-mini-windows-support-20260811.json).
- [Bonsai 2 Q8 CUDA manifest](https://github.com/timtoole02/Camelid/blob/main/qa/bonsai2/cuda-q8/manifest.json) and [reproduction workflow](https://github.com/timtoole02/Camelid/blob/main/qa/bonsai2/cuda-q8/README.md) (Windows x86_64, 2026-10-16).
- [TinyLlama corrected-tokenizer bundle](https://github.com/timtoole02/Camelid/blob/main/qa/evidence-bundles/spm-flat-scores-20261002/README.md) (2026-10-02; the full-gate refresh is still pending).

Row-specific collections worth knowing:

- [`qa/gemma4/`](https://github.com/timtoole02/Camelid/tree/main/qa/gemma4) — Gemma 4 prompt packs and pinned llama.cpp `5d56eff` oracles
- [`qa/ornith/`](https://github.com/timtoole02/Camelid/tree/main/qa/ornith) — Ornith/`qwen35` parity, tool-call, and constrained-VRAM receipts
- [`qa/agent-eval/`](https://github.com/timtoole02/Camelid/tree/main/qa/agent-eval) — the per-row PASS receipts that are the promotion basis for `tool_capable`

To reproduce these yourself, see [[Reproducing Parity Audits]]. For per-row blocker detail, see [`STATUS.md`](https://github.com/timtoole02/Camelid/blob/main/docs/reference/STATUS.md) and [`FULL_SUPPORT_BLOCKER_MATRIX.md`](https://github.com/timtoole02/Camelid/blob/main/docs/archive/campaigns/FULL_SUPPORT_BLOCKER_MATRIX.md).

---

Next: [[Reproducing Parity Audits]] · [[Roadmap & Promotion Criteria]] · [[Model Catalog]]
