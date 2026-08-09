# Compatibility & Evidence

> How Camelid decides what it may call "supported", what "exact-row support" means, and why *same family / same quant / same tokenizer is not enough*. The authoritative contract is [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md); this page summarizes and links it.

**Contents**
- [The one release question](#the-one-release-question)
- [Posture legend](#posture-legend)
- [The live ledger](#the-live-ledger)
- [Not yet supported](#not-yet-supported)
- [What "exact-row support" means](#what-exact-row-support-means)
- [Platform and GPU claims](#platform-and-gpu-claims)
- [The governing rules](#the-governing-rules)
- [Evidence anchors](#evidence-anchors)

> [!WARNING]
> **Evidence boundary.** A claim is only true if it maps to an exact row in [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md). If a statement cannot be reduced to a specific row + quant + checked envelope, Camelid does **not** publish it as product truth — and neither does this wiki. Nothing adjacent inherits support.

## The one release question

`COMPATIBILITY.md` exists to answer a single question: **may Camelid honestly say this exact lane is supported yet?** README copy, `/api/capabilities`, frontend readiness text, and this wiki all mirror that ledger. If any surface sounds broader, it is stale and must be brought back to the ledger.

This page is a summary of a document that runs to several thousand lines of per-row detail. For any row you actually depend on, read its entry in `COMPATIBILITY.md` — the qualifiers are the point.

## Posture legend

| Dot | Label | Definition |
|---|---|---|
| 🟢 | **Supported** | The exact model file, tokenizer path, quantization, API surface, and evidence bundle are all in place. |
| 🟡 | **Acceptance target** | Camelid has *chosen* the next exact lane to prove — runtime support does not exist yet. |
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
| 🟢 | **TinyLlama 1.1B Chat Q8_0** | Verified support — parity, API/WebUI, template shapes, bounded context, RSS/perf. The canonical full gate. | 512 |
| 🟢 | Llama 3.2 1B Instruct Q8_0 | Verified support (bounded) — compact/broader parity, metadata-Jinja row template, unique-chat RSS/perf. | 512 / 1024 / 2048 / 4096 / 8192 |
| 🟢 | Llama 3.2 1B Instruct IQ4_XS | Exact-row smoke, GPU-resident/CPU raw-completion parity **only**. First i-quant row. | — |
| 🟢 | Llama 3.2 1B Instruct Q4_K_M | GPU-resident parity-certified exact-row smoke (raw greedy decode). | — |
| 🟢 | Llama 3.2 3B Instruct Q8_0 | Exact-row smoke anchored to the canonical GGUF (sha256 `f34112a1…`) — anchored raw-decode context ladder. | 512 → 8192 (raw-decode) |
| 🟢 | Llama 3.2 3B Instruct Q4_K_M | GPU-resident parity-certified exact-row smoke (mixed Q4_K + Q6_K). | — |
| 🟢 | Llama 3.2 3B Instruct Q5_K_M | GPU-resident parity-certified exact-row smoke (mixed Q5_K + Q6_K). | — |
| 🟢 | Llama 3 8B Instruct Q8_0 | Verified support (bounded) — compact + broader parity, API/WebUI, bounded memory, template shapes. | 512 / 1024 / 2048 |
| 🟢 | Mistral 7B Instruct v0.3 Q8_0 | Supported exact-row smoke — tokenizer/template, 50-token parity, GPU-vs-CPU greedy parity. | 512 / 1024 / 2048 + checked 4096 / 8192 |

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
| 🟢 | Gemma 4 E4B-It Q8_0 | As E2B-It; the QAT `q4_0` row runs the same GPU-resident path |
| 🟢 | DiffusionGemma 26B-A4B-It Q4_K_M | Supported (experimental) via the dedicated `camelid diffusion-gemma-chat` lane, CPU-pure build only |
| ⚪ | Gemma 4 12B-It Q8_0 | Active validation, two-Mac distributed lane **only** — not promoted to support |
| ⚪ | Gemma 4 26B-A4B-It QAT Q4_0 | Active validation, two-Mac distributed lane **only** — not promoted to support |

### PrismML Bonsai

All seven rows are supported exact-row chat smoke on **macOS Apple Silicon Metal and Windows x86_64 CUDA**.

| Posture | Exact row | Notes |
|---|---|---|
| 🟢 | Bonsai 4B Q1_0 · Ternary Bonsai 4B Q2_0 · Ternary Bonsai 4B PQ2_0 | `qwen3` dense graph |
| 🟢 | Bonsai 8B Q1_0 · Ternary Bonsai 8B Q2_0 | `qwen3` dense graph |
| 🟢 | Bonsai 27B Q1_0 · Ternary Bonsai 27B Q2_0 | `qwen35` hybrid graph; text **and single-image** Chat Completions/WebUI smoke with the hash-pinned Q8_0 projector |

### Other

| Posture | Row | Status |
|---|---|---|
| ⚪ | LFM2.5-2.6B Q8_0 | Active validation, **not promoted**. First `lfm2` row; serves through a GPU-resident Metal lane by default on Apple Silicon (opt out with `CAMELID_LFM2_METAL=0`) |
| ⚪ | Mixtral-8x7B-Instruct-v0.1 Q8_0 | Active validation — bounded one-token MoE evidence only; later-generation divergence and a continuation HTTP hang remain unresolved |

## Not yet supported

| Posture | Row(s) | Why |
|---|---|---|
| 🟡 | Qwen2.5-7B-Instruct Q8_0 · gemma-2-9b-it Q8_0 | Planned exact-row candidates; acquisition/tokenizer planning only |
| ⚫ | Phi-3-mini-4k-instruct Q8_0 | **Formal HOLD** — in the pull catalog and loads on the experimental lane, but holds no `/api/capabilities` row. Prompt-token parity passes; two blockers stand: an SPM rstrip seam on chat special tokens (whose fix would touch the shared SPM tokenizer under parity-locked rows) and temperature-0 non-determinism on this row. Sealed verdict: `qa/muster/HOLD-phi3-mini-4k-instruct-q8_0.json` |
| ⚫ | Gemma 4 26B-A4B **Q8_0** (26.9 GB), 31B, `gemma4-assistant` MTP rows | Over the 2×16 GB envelope, or no oracle exists. Typed errors |
| ⚫ | Neighboring quantizations of certified rows | Each quant needs its own row-specific parity bundle |
| ⚫ | Remote image URLs, multiple images, audio/video, vision-plus-tools | Typed `unsupported_*` |
| ⚫ | Unrecognized quantization formats | Fail closed |

Some catalog rows — Phi-3, the DeepSeek R1 distills, Qwen2.5 Coder, Command R — download and run without carrying a full exact-row parity claim in the at-a-glance contract. Phi-3 is the one with a formally sealed HOLD; the others simply have no ledger row yet. See [[Model Catalog]] for the catalog-vs-ledger distinction, and check `/api/capabilities` for what a loaded row actually reports.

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

Platform support is row-exact too. Camelid's primary validated hosts are macOS (Apple Silicon / Metal) and Ubuntu x86_64; **Windows x86_64 is a tracked platform** with its own artifact-backed evidence.

**Windows CPU (MSVC).** The repo-health gate is green on `windows-latest` in CI. TinyLlama reproduces the same output-projection layout, first-token, and 50-token parity as the other hosts. The four dense Qwen3 Q8_0 ChatML rows (0.6B/1.7B/4B/8B) are parity-validated on both the scalar reference path and the AVX2 Q8 path, which is bit-identical to scalar.

**Windows CUDA.** Experimental. The same four Qwen3 rows are GPU-parity-validated — GPU decode and single-shot prefill token-and-text-identical to the CPU reference — on an **RTX 3060 Laptop GPU (6 GB), driver 576.83, CUDA 12.9**.

> [!IMPORTANT]
> CUDA results are **specific to the recorded GPU, driver, and CUDA version**. f32 reduction order is GPU-specific, so other cards are not covered by those bundles. Compiling the CUDA path into a build is a build-wiring fact, not a support claim. No Windows throughput is claimed.

**Known Windows gaps:** WebUI/frontend smoke, longer/model-native context, thinking mode, and Windows parity bundles for the Llama 3.2 1B/3B rows. Those lanes generate correctly and agree with the GPU lane, but their Windows bundles are still follow-up.

**Comparator caveat.** The Windows bundles compare against on-disk llama.cpp `9632` (`acd79d603`), not the `5d56eff` pinned by the macOS/Ubuntu Qwen3 bundles. That is a fresh per-platform parity claim, not bit-exact continuity with the earlier bundles.

## The governing rules

Three rules keep every surface honest:

- **Support rule** — nothing adjacent inherits support across model size, quantization, tokenizer lane, API surface, platform, or frontend state.
- **Credit rule** — visible **llama.cpp / ggml** acknowledgement and the MIT notice remain part of every parity-backed release claim. See [[Contributing & Validation]] and the footer of every page.
- **Capacity rule** — the model-fit advisor is a *capacity* signal (can this host load and run a row), reported separately from support. A "fits" verdict never implies parity, validation, or support; it does not appear in `model_compatibility` and cannot promote any row.

## Evidence anchors

Every supported claim traces to a committed bundle under [`qa/evidence-bundles/`](https://github.com/timtoole02/Camelid/tree/main/qa/evidence-bundles), each carrying a manifest, capability snapshot, parity JSON, and `SHA256SUMS`.

The canonical index of durable anchors is maintained in exactly one place so it cannot drift: [`STATUS.md` → Durable evidence anchors](https://github.com/timtoole02/Camelid/blob/main/STATUS.md#durable-evidence-anchors).

Row-specific collections worth knowing:

- [`qa/gemma4/`](https://github.com/timtoole02/Camelid/tree/main/qa/gemma4) — Gemma 4 prompt packs and pinned llama.cpp `5d56eff` oracles
- [`qa/ornith/`](https://github.com/timtoole02/Camelid/tree/main/qa/ornith) — Ornith/`qwen35` parity, tool-call, and constrained-VRAM receipts
- [`qa/agent-eval/`](https://github.com/timtoole02/Camelid/tree/main/qa/agent-eval) — the per-row PASS receipts that are the promotion basis for `tool_capable`

To reproduce these yourself, see [[Reproducing Parity Audits]]. For per-row blocker detail, see [`STATUS.md`](https://github.com/timtoole02/Camelid/blob/main/STATUS.md) and [`FULL_SUPPORT_BLOCKER_MATRIX.md`](https://github.com/timtoole02/Camelid/blob/main/FULL_SUPPORT_BLOCKER_MATRIX.md).

---

Next: [[Reproducing Parity Audits]] · [[Roadmap & Promotion Criteria]] · [[Model Catalog]]
