![Camelid](https://github.com/timtoole02/Camelid/raw/main/assets/camelid-banner.png)

[![CI](https://github.com/timtoole02/Camelid/actions/workflows/ci.yml/badge.svg)](https://github.com/timtoole02/Camelid/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/timtoole02/Camelid/blob/main/LICENSE)
![Language: Rust](https://img.shields.io/badge/language-Rust-orange.svg)
![Platform: Apple Silicon · CPU](https://img.shields.io/badge/platform-Apple%20Silicon%20·%20CPU-lightgrey.svg)

> Camelid is a Rust-native local LLM inference engine — GGUF in, OpenAI-style API out — that picks **trust over breadth**: every supported row is a single exact GGUF at a single quantization, gated on token-for-token parity with a reference implementation and backed by a committed evidence bundle. Anything not on the ledger **fails closed** with a typed error.

This wiki **mirrors** the repo's source-of-truth docs; it never forks them. Where content overlaps [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md), this wiki summarizes and links so it cannot drift. **If this wiki and `COMPATIBILITY.md` ever disagree, `COMPATIBILITY.md` wins.**

## Release ledger (front and center)

Posture legend, used in every table on this wiki:

| Dot | Posture | Meaning |
|---|---|---|
| 🟢 | **Supported** | Exact family + tokenizer + quant + API surface + evidence bundle are all in place. |
| 🟡 | **Acceptance target** | The next exact lane chosen to prove — not runtime support yet. |
| ⚪ | **Evidence-only** | Useful artifacts exist, but they do **not** promote this or any neighboring row. |
| ⚫ | **Groundwork / fail-closed** | Implementation or recon exists, but the product says *not supported* and rejects the row. |

### Supported exact rows

Each row is one exact GGUF at one quantization. Support never inherits to a neighboring size, quant, tokenizer, or context length.

| Posture | Exact row | Quant | Serve lane | Checked context |
|---|---|---|---|---|
| 🟢 | **TinyLlama 1.1B Chat** | Q8_0 | single-node | 512 |
| 🟢 | Llama 3.2 1B Instruct | Q8_0 | single-node | 512 / 1024 / 2048 / 4096 / 8192 |
| 🟢 | Llama 3.2 3B Instruct | Q8_0 | single-node | 512 / 1024 / 2048 |
| 🟢 | Llama 3 8B Instruct | Q8_0 | single-node | 512 / 1024 / 2048 |
| 🟢 | Mistral 7B Instruct v0.3 | Q8_0 | single-node | 512 / 1024 / 2048 / 4096 / 8192 |
| 🟢 | Qwen3 1.7B (ChatML, thinking-disabled) | Q8_0 | single-node | short chat smoke (1/5/50 tok) |
| 🟢 | Qwen3 0.6B (ChatML, thinking-disabled) | Q8_0 | single-node | short chat smoke (1/5/50 tok) |
| 🟢 | Gemma 4 E2B-It | Q8_0 | single-node (CPU + Metal) | 512 / 1024 / 2048 / 4096 / 8192 |
| 🟢 | Gemma 4 E4B-It | Q8_0 | single-node (CPU + Metal) | 512 / 1024 / 2048 / 4096 / 8192 |
| 🟢 | Gemma 4 12B-It | Q8_0 | two-Mac distributed | none (exact-row smoke) |
| 🟢 | Gemma 4 26B-A4B-It QAT (128-expert MoE) | Q4_0 | two-Mac distributed | none (exact-row smoke) |

> [!NOTE]
> **TinyLlama 1.1B Chat Q8_0 is the canonical verified gate**, and the four-row core ledger is TinyLlama + the three Llama rows above. The Llama claims are *exact-row only* — there is **no broad Llama-family generation lane**. The Mistral, Qwen3, and Gemma 4 rows are independent exact-row claims, each with its own bundle. See [[Compatibility & Evidence]] for the per-row scope.

### Fail-closed (by design)

| Posture | Row(s) | Why |
|---|---|---|
| ⚪ | Mixtral-8x7B-Instruct-v0.1 Q8_0 | Active validation: bounded one-token MoE evidence only; later-generation diverges + continuation HTTP hang unresolved. |
| 🟡 | Qwen2.5-7B-Instruct Q8_0, gemma-2-9b-it Q8_0 | Planned exact-row candidates; acquisition/tokenizer planning only. |
| ⚫ | Other Qwen3 sizes/variants, Qwen3-MoE (A3B), thinking-mode generation | No exact-row evidence. |
| ⚫ | Gemma 4 26B-A4B **Q8_0** (26.9 GB), 31B, MTP/drafter rows, **DiffusionGemma 26B-A4B** | Over the 2×16 GB envelope, or a non-autoregressive architecture. |
| ⚫ | All other quantizations, multimodal input | Not validated in v0.1. |

## Start here (reading path)

1. **[[Quick Start]]** — build/run the supported TinyLlama Q8_0 path and see the first token.
2. **[[Compatibility & Evidence]]** — what "exact-row support" means and how to read the ledger.
3. **[[API Reference]]** — the OpenAI-style and health/discovery endpoints.
4. **[[Architecture]]** — module boundaries and the inference flow.
5. **[[Reproducing Parity Audits]]** — run the parity harnesses yourself.
6. **[[Roadmap & Promotion Criteria]]** — what each non-supported row must satisfy to move.
7. **[[Contributing & Validation]]** — the validation gate and the naming/credit rules.

## Source-of-truth docs

- [README](https://github.com/timtoole02/Camelid/blob/main/README.md) · [COMPATIBILITY.md](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md) (authoritative) · [STATUS.md](https://github.com/timtoole02/Camelid/blob/main/STATUS.md) · [ROADMAP.md](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md)
- [SUPPORT_MATRIX_v0.1.md](https://github.com/timtoole02/Camelid/blob/main/SUPPORT_MATRIX_v0.1.md) · [ARCHITECTURE.md](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/ARCHITECTURE.md) · [DOCS.md](https://github.com/timtoole02/Camelid/blob/main/DOCS.md)

> [!IMPORTANT]
> **Naming:** the crate, binary, and command are all `camelid` (env vars `CAMELID_*`). The legacy name `backendinference` is forbidden by the repo's public-scrub CI — see decision [D2](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/DECISIONS.md).

> [!NOTE]
> **Credit:** Camelid's tokenizer, reference compatibility layouts, and parity baselines are checked against [`llama.cpp`](https://github.com/ggml-org/llama.cpp) (© 2023–2026 The ggml authors, MIT). Camelid keeps its own Rust-native codebase while crediting the `ggml` ecosystem.
