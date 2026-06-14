# Compatibility & Evidence

> How Camelid decides what it may call "supported", what "exact-row support" means, and why *same family / same quant / same tokenizer is not enough*. The authoritative contract is [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md); this page summarizes and links it.

**Contents**
- [The one release question](#the-one-release-question)
- [Release-language definitions](#release-language-definitions)
- [Supported rows (the live ledger)](#supported-rows-the-live-ledger)
- [Fail-closed rows](#fail-closed-rows)
- [What "exact-row support" means](#what-exact-row-support-means)
- [The two governing rules](#the-two-governing-rules)
- [Evidence anchors](#evidence-anchors)

> [!WARNING]
> **Evidence boundary.** A claim is only true if it maps to an exact row in [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md). If a statement cannot be reduced to a specific row + quant + checked envelope, Camelid does **not** publish it as product truth — and neither does this wiki. Nothing adjacent inherits support.

## The one release question

`COMPATIBILITY.md` exists to answer a single question: **may Camelid honestly say this exact lane is supported yet?** README copy, `/api/capabilities`, frontend readiness text, and this wiki all mirror that ledger. If any surface sounds broader, it is stale and must be brought back to the ledger.

## Release-language definitions

Legend used across the wiki (see [[Home]]):

| Dot | Label | Definition |
|---|---|---|
| 🟢 | **Supported** | The exact model family, tokenizer path, quantization, API surface, and evidence bundle are all in place. |
| 🟡 | **Acceptance target** | Camelid has *chosen* the next exact lane to prove — runtime support does not exist yet. |
| ⚪ | **Evidence-only** | The row has useful artifacts, but they do not promote it or any neighbor. |
| ⚫ | **Groundwork / fail-closed** | Implementation or recon pieces exist, but the product must still say *not supported*. |

## Supported rows (the live ledger)

Mirrors the at-a-glance contract in `COMPATIBILITY.md`. Read each row literally — the public claim is bounded to the checked envelope and nothing wider.

| Posture | Exact row | Public claim | Checked context | Do **not** claim |
|---|---|---|---|---|
| 🟢 | TinyLlama 1.1B Chat Q8_0 | Verified support: parity, API/WebUI, template-shape, bounded context, RSS/perf. | 512 | Neighboring TinyLlama variants, other quants, broad LLaMA-family. |
| 🟢 | Llama 3.2 1B Instruct Q8_0 | Verified support (bounded): load, completions, chat, WebUI, compact/broader parity, metadata-Jinja row template, template-shapes, RSS/perf. | 512 / 1024 / 2048 / 4096 / 8192 | Model-native context beyond packs, arbitrary templates, throughput, portability, neighboring/broad-family. |
| 🟢 | Llama 3.2 3B Instruct Q8_0 | Supported exact-row smoke: canonical Ubuntu API/WebUI refresh (head `e9f926e`), compact/broader 50-token parity, five-prompt API smoke, template evidence, RSS/perf, Q8 first-token probe. | 512 / 1024 / 2048 | Larger context, throughput, portability, neighboring/broad-family. |
| 🟢 | Llama 3 8B Instruct Q8_0 | Verified support (bounded): compact + broader 50-token parity, API/WebUI, bounded memory, template-shapes, RSS/Q8 read counters, lazy-Q8 hot-path probes. | 512 / 1024 / 2048 (1024/2048 tied to head `8e26be0a73c0`) | Context beyond packs, arbitrary templates, throughput, portability, neighboring/broad 8B-family. |
| 🟢 | Mistral 7B Instruct v0.3 Q8_0 | Supported exact-row smoke (promoted post-v0.1.0, head `d7b1699`): tokenizer/template, 1-token, broader 50-token, GPU-vs-CPU greedy parity, support-promotion API/WebUI smoke. | 512 / 1024 / 2048 + checked 4096 / 8192 | Mistral-family, neighboring variants, arbitrary templates, context beyond packs, throughput. |
| 🟢 | Qwen3 1.7B Q8_0 | Supported exact-row smoke (ChatML, **thinking disabled**): qwen2 BPE pre-tokenizer, per-head QK-norm + NEOX RoPE, ChatML renderer, token-AND-text parity at 1/5/50 tokens, API smoke. | short chat smoke only | Other Qwen3 sizes/variants/quants, Qwen3-MoE (A3B), longer context, thinking-mode, broad Qwen-family. |
| 🟢 | Qwen3 0.6B Q8_0 | Supported exact-row smoke (ChatML, **thinking disabled**): same `qwen3` engine + explicit head_dim path; token-AND-text parity at 1/5/50 tokens. | short chat smoke only | Other Qwen3 sizes/variants/quants, MoE, longer context, thinking-mode, broad Qwen-family. |
| 🟢 | Gemma 4 E2B-It Q8_0 | Supported exact-row smoke on the from-scratch `gemma4` engine: five-prompt greedy parity vs pinned llama.cpp `5d56eff` on **CPU and Metal GPU-resident** runtime, reference-exact template shapes, API/streaming smoke. | 512 / 1024 / 2048 / 4096 / 8192 (10/10 cells full-budget) | Gemma-family, multimodal, context beyond packs, throughput, neighboring rows. |
| 🟢 | Gemma 4 E4B-It Q8_0 | As E2B-It; QAT `q4_0` row runs the same GPU-resident path (Q4_0 projections on GPU, Q6_K tied head on CPU). | 512 / 1024 / 2048 / 4096 / 8192 (10/10 cells full-budget) | Gemma-family, multimodal, context beyond packs, throughput, neighboring rows. |
| 🟢 | Gemma 4 12B-It Q8_0 | Supported exact-row smoke, **two-Mac distributed lane only**: distributed sharding token-identical to single-node (3/5 match comparator full-budget + 2 recorded reference frontiers); distributed SERVE + WebUI smoke green. | none | Single-node support, GPU full-row, context/perf claims; anything beyond the two-Mac lane. |
| 🟢 | Gemma 4 26B-A4B-It QAT Q4_0 (128-expert MoE) | Supported exact-row smoke, **two-Mac distributed lane only**: A4B MoE forward (dense shared-expert + sparse top-8); basic_v1 pack 2/5 full-budget token-identical + 3/5 probe-verified knife-edge frontiers; distributed == single-node. | none | Single-node support, GPU residency, context/perf claims; anything beyond the two-Mac lane. |

> [!NOTE]
> The original **four-row release ledger** is TinyLlama + Llama 3.2 1B + Llama 3.2 3B + Llama 3 8B. These Llama claims are exact-row only — **no broad Llama 3-family generation lane exists**. STATUS.md/ROADMAP.md (dated 2026-05-31/06-01) still describe Mistral as "evidence-only active validation"; the authoritative `COMPATIBILITY.md` and README record it as **supported exact-row smoke** (promoted post-v0.1.0 at head `d7b1699`). When they differ, `COMPATIBILITY.md` wins.

## Fail-closed rows

| Posture | Row(s) | Status |
|---|---|---|
| ⚪ | Mixtral-8x7B-Instruct-v0.1 Q8_0 | Active validation: bounded one-token backend MoE evidence only; Gate 9A later-generation diverges and a continuation HTTP hang is unresolved. No API/WebUI/readiness claim. |
| 🟡 | Qwen2.5-7B-Instruct Q8_0 · gemma-2-9b-it Q8_0 | Planned exact-row candidates; acquisition/tokenizer planning only. |
| ⚫ | Other Qwen3 sizes/variants, base variants, Qwen3-MoE (A3B), thinking-mode generation | Fail closed. |
| ⚫ | Gemma 4 26B-A4B **Q8_0** (26.9 GB), 31B, `gemma4-assistant` MTP rows | Over the 2×16 GB envelope / no oracle; typed errors. |
| ⚫ | DiffusionGemma 26B-A4B | Recognized but a discrete block-diffusion encoder-decoder — not runnable on an autoregressive engine ([recon](https://github.com/timtoole02/Camelid/blob/main/docs/recon/DIFFUSIONGEMMA_26B_A4B_RECON.md)). |
| ⚫ | Multimodal input, all other quantizations | Typed `unsupported_*` errors in v0.1. |

## What "exact-row support" means

A "row" is **one exact GGUF at one quantization**, identified down to family, size, Instruct/Chat variant, tokenizer path, quant, and the checked smoke/parity/context envelope. Support is granted to *that artifact*, not to the model "kind".

> [!WARNING]
> **Same family / quant / tokenizer is not enough.** Support does **not** spread across nearby sizes, neighboring quantizations, matching tokenizers, API surfaces, frontend states, or context buckets. Concretely:
> - A 1B row does not promote a 3B or 8B row.
> - Metadata parsing does not imply tokenizer parity.
> - Tokenizer parity does not imply generation support.
> - Tensor loading does not imply safe execution.
> - A first-token artifact does not promote longer-context correctness.
> - A benchmark does not promote portability or production-readiness.

## The two governing rules

From `COMPATIBILITY.md` — these keep every surface honest:

- **Support rule:** nothing adjacent inherits support across model size, quantization, tokenizer lane, API surface, or frontend state.
- **Credit rule:** visible **llama.cpp / ggml** acknowledgement and the MIT notice remain part of every parity-backed release claim. See [[Contributing & Validation]] and the footer of every page.

## Evidence anchors

Every supported claim traces to a committed bundle under [`qa/evidence-bundles/`](https://github.com/timtoole02/Camelid/tree/main/qa/evidence-bundles). Representative anchors:

- Four-row public smoke + checksums: `qa/evidence-bundles/four-row-public-20260503T024327Z/`
- First bounded 512-context pack (all four Llama rows): `qa/evidence-bundles/four-row-context-512-20260505T051510Z-head-b403884/`
- Llama 3.2 1B 4096 / 8192: `…/llama32-1b-context-4096-current-head-…-head-470388f/`, `…-8192-…-head-aaf9207d1669/`
- Llama 3 8B 1024/2048 (head `8e26be0a73c0`): `…/llama3-8b-context-1024-2048-current-head-20260509T041451Z-head-8e26be0a73c0/`
- Mistral support-promotion (head `d7b1699`): `…/mistral-7b-v0.3-q8-support-promotion-20260605T090914Z-head-d7b1699/`
- Qwen3 1.7B / 0.6B ChatML parity: `…/qwen3-1.7b-q8-chatml-parity-…-head-f41e374/`, `…/qwen3-0.6b-q8-chatml-parity-…-head-63bf015/`
- Gemma 4 packs/oracles: [`qa/gemma4/`](https://github.com/timtoole02/Camelid/tree/main/qa/gemma4) (prompt packs + pinned llama.cpp `5d56eff` oracles)

To reproduce these yourself, see [[Reproducing Parity Audits]]. For per-row blocker detail, see [`STATUS.md`](https://github.com/timtoole02/Camelid/blob/main/STATUS.md) and [`FULL_SUPPORT_BLOCKER_MATRIX.md`](https://github.com/timtoole02/Camelid/blob/main/FULL_SUPPORT_BLOCKER_MATRIX.md).

---

Next: [[Reproducing Parity Audits]] · [[Roadmap & Promotion Criteria]] · [[API Reference]]
