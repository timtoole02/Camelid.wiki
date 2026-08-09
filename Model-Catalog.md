# Model Catalog

> Every model `camelid pull` can fetch, how pull IDs resolve, what each one costs in disk, and — importantly — how the download catalog differs from the validated support ledger.

**Contents**
- [Catalog vs. support ledger](#catalog-vs-support-ledger)
- [Using `camelid pull`](#using-camelid-pull)
- [Recommended starting points](#recommended-starting-points)
- [The full catalog](#the-full-catalog)
- [PrismML Bonsai and vision](#prismml-bonsai-and-vision)
- [Distributed and experimental rows](#distributed-and-experimental-rows)
- [Quantization formats](#quantization-formats)

## Catalog vs. support ledger

These are two different lists and conflating them is the most common misreading of the project.

| | What it is | Where it lives |
|---|---|---|
| **The catalog** | Curated, hash-pinned GGUFs that `camelid pull` will download and the engine will load. | This page; `camelid pull` with no argument |
| **The support ledger** | Exact rows carrying a *validated* claim — token-for-token parity against a pinned llama.cpp reference, plus API/WebUI evidence and a committed bundle. | [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md), summarized in [[Compatibility & Evidence]] |

Most catalog rows are on the ledger. Some are downloadable and runnable without carrying a full parity claim, and the ledger says so per row. `GET /api/capabilities` reports the live status of whatever is loaded, including its `support_level`.

One row is explicitly held rather than merely unproven: **Phi-3-mini-4k-instruct Q8_0** downloads and loads, but is not advertised as supported and holds no capabilities row. Its blockers — an SPM rstrip seam on chat special tokens, and non-determinism at temperature 0 — are named in the sealed verdict at `qa/muster/HOLD-phi3-mini-4k-instruct-q8_0.json`.

> [!IMPORTANT]
> Support never inherits. A validated 1B row says nothing about the 3B file next to it, a different quantization of the same model, or the same file on a different GPU. See [[Compatibility & Evidence]].

## Using `camelid pull`

```bash
camelid pull                    # list the whole catalog
camelid pull 3b_instruct_q8     # download one row into ./models
camelid pull mistral            # substring match works
```

Pull IDs resolve by **unique substring**. If a fragment matches several rows, Camelid lists the matches instead of guessing — so `qwen3_4b` prompts you to disambiguate between the Q8_0 and Q4_K_M rows, while `mistral` resolves cleanly.

Downloads land in `./models` (or `CAMELID_MODELS_DIR` / `--models-dir`; see [[Installation & Platforms]]). In the desktop app, the **Models** page does the same thing with a progress UI, and handles paired artifacts like vision projectors automatically.

## Recommended starting points

| Goal | Model | Pull ID | Size |
|---|---|---|---:|
| Smallest end-to-end test | TinyLlama 1.1B Chat Q8_0 | `tinyllama` | 1.2 GB |
| **Recommended first model** | Llama 3.2 3B Instruct Q8_0 | `3b_instruct_q8` | 3.4 GB |
| Fits a 16 GB Apple Silicon Mac | Mistral 7B Instruct v0.3 Q8_0 | `mistral` | 7.7 GB |
| Reasoning and coding on a small budget | Qwen3 4B Q4_K_M | `qwen3_4b_q4` | 2.5 GB |
| Compact PrismML GPU model | Bonsai 4B Q1_0 | `bonsai_4b_q1` | 0.6 GB |
| Browser/API vision | Bonsai 27B Q1_0 | `bonsai_27b_q1` | 3.8 GB |

## The full catalog

| Model | Quant | Arch | Size | Pull ID | GGUF file |
|---|---|---|---:|---|---|
| **TinyLlama 1.1B Chat** | `Q8_0` | `llama` | 1.2 GB | `tinyllama` | `tinyllama-1.1b-chat-v1.0.Q8_0.gguf` |
| **Llama 3.2 1B Instruct** | `Q8_0` | `llama` | 1.3 GB | `1b_instruct_q8` | `Llama-3.2-1B-Instruct-Q8_0.gguf` |
| **Llama 3.2 1B Instruct** | `IQ4_XS` | `llama` | 0.7 GB | `iq4_xs` | `Llama-3.2-1B-Instruct-IQ4_XS.gguf` |
| **Llama 3.2 3B Instruct** | `Q8_0` | `llama` | 3.4 GB | `3b_instruct_q8` | `Llama-3.2-3B-Instruct-Q8_0.gguf` |
| **Llama 3.2 3B Instruct** | `Q4_K_M` | `llama` | 2.0 GB | `3b_instruct_q4` | `Llama-3.2-3B-Instruct-Q4_K_M.gguf` |
| **Llama 3.2 3B Instruct** | `Q5_K_M` | `llama` | 2.3 GB | `3b_instruct_q5` | `Llama-3.2-3B-Instruct-Q5_K_M.gguf` |
| **Llama 3 8B Instruct** | `Q8_0` | `llama` | 8.5 GB | `llama3_8b` | `Meta-Llama-3-8B-Instruct.Q8_0.gguf` |
| **Llama 3.1 8B Instruct** | `Q8_0` | `llama` | 8.5 GB | `llama31_8b` | `Meta-Llama-3.1-8B-Instruct-Q8_0.gguf` |
| **Gemma 3 1B-It** | `Q8_0` | `gemma3` | 1.1 GB | `gemma_3_1b` | `gemma-3-1b-it-Q8_0.gguf` |
| **Gemma 4 E2B-It** | `Q8_0` | `gemma4` | 5.0 GB | `gemma4_e2b` | `gemma-4-E2B-it-Q8_0.gguf` |
| **Gemma 4 E4B-It** | `Q8_0` | `gemma4` | 8.2 GB | `gemma4_e4b` | `gemma-4-E4B-it-Q8_0.gguf` |
| **Gemma 4 12B-It** — two-Mac distributed | `Q8_0` | `gemma4` | 12.7 GB | `gemma4_12b` | `gemma-4-12b-it-Q8_0.gguf` |
| **Gemma 4 26B-A4B-It QAT** — two-Mac distributed MoE | `Q4_0` | `gemma4` | 14.4 GB | `gemma4_26b` | `gemma-4-26B_q4_0-it.gguf` |
| **Qwen3 0.6B** | `Q8_0` | `qwen3` | 0.6 GB | `qwen3_0_6b` | `Qwen3-0.6B-Q8_0.gguf` |
| **Qwen3 1.7B** | `Q8_0` | `qwen3` | 1.8 GB | `qwen3_1_7b` | `Qwen3-1.7B-Q8_0.gguf` |
| **Qwen3 4B** | `Q8_0` | `qwen3` | 4.3 GB | `qwen3_4b_q8` | `Qwen3-4B-Q8_0.gguf` |
| **Qwen3 4B** | `Q4_K_M` | `qwen3` | 2.5 GB | `qwen3_4b_q4` | `Qwen3-4B-Q4_K_M.gguf` |
| **Qwen3 8B** | `Q8_0` | `qwen3` | 8.7 GB | `qwen3_8b` | `Qwen3-8B-Q8_0.gguf` |
| **Mistral 7B Instruct v0.3** | `Q8_0` | `llama` | 7.7 GB | `mistral` | `Mistral-7B-Instruct-v0.3-Q8_0.gguf` |
| **Phi-3-mini-4k-instruct** | `Q8_0` | `phi3` | 4.1 GB | `phi3` | `Phi-3-mini-4k-instruct-Q8_0.gguf` |
| **DeepSeek R1 Distill Qwen 7B** | `Q8_0` | `qwen25` | 8.1 GB | `distill_qwen` | `DeepSeek-R1-Distill-Qwen-7B-Q8_0.gguf` |
| **DeepSeek R1 Distill Llama 8B** | `Q8_0` | `llama` | 8.5 GB | `distill_llama` | `DeepSeek-R1-Distill-Llama-8B-Q8_0.gguf` |
| **Qwen2.5 Coder 7B** | `Q8_0` | `qwen25` | 8.1 GB | `qwen25_coder` | `qwen2.5-coder-7b-instruct-q8_0.gguf` |
| **Cohere Command R v01** | `Q8_0` | `command-r` | 37.2 GB | `command_r` | `c4ai-command-r-v01-Q8_0.gguf` |
| **Ornith 1.0 9B** — hybrid DeltaNet, `tool_capable` | `Q8_0` | `qwen35` | 9.5 GB | `ornith` | `ornith-1.0-9b-Q8_0.gguf` |
| **Bonsai 4B** | `Q1_0` | `qwen3` | 0.6 GB | `bonsai_4b_q1` | `Bonsai-4B-Q1_0.gguf` |
| **Ternary Bonsai 4B** | `Q2_0` | `qwen3` | 1.1 GB | `bonsai_4b_q2` | `Ternary-Bonsai-4B-Q2_0.gguf` |
| **Ternary Bonsai 4B** | `PQ2_0` | `qwen3` | 1.1 GB | `bonsai_4b_pq2` | `Ternary-Bonsai-4B-PQ2_0.gguf` |
| **Bonsai 8B** | `Q1_0` | `qwen3` | 1.2 GB | `bonsai_8b_q1` | `Bonsai-8B-Q1_0.gguf` |
| **Ternary Bonsai 8B** | `Q2_0` | `qwen3` | 2.2 GB | `bonsai_8b_q2` | `Ternary-Bonsai-8B-Q2_0.gguf` |
| **Bonsai 27B** | `Q1_0` | `qwen35` | 3.8 GB | `bonsai_27b_q1` | `Bonsai-27B-Q1_0.gguf` |
| **Ternary Bonsai 27B** | `Q2_0` | `qwen35` | 7.2 GB | `bonsai_27b_q2` | `Ternary-Bonsai-27B-Q2_0.gguf` |

> [!NOTE]
> Command R requires a workstation-class host. The two distributed Gemma 4 rows are validated on a layer-sharded two-host lane and do not fit on a single 16 GB machine — see [below](#distributed-and-experimental-rows).

The **Arch** column reports what each GGUF declares in `general.architecture`. It is not cosmetic: the label binds a specific engine. Note that it is *not* uniform inside the Bonsai family — the 4B and 8B files declare `qwen3` and only the 27B files declare `qwen35`. That split is real, not a typo, and the two labels run different graphs.

## PrismML Bonsai and vision

Seven hash-pinned PrismML Bonsai GGUFs are supported on **Apple Silicon Metal and Windows x86_64 CUDA**: 4B Q1/Q2/PQ2, 8B Q1/Q2, and 27B Q1/Q2.

Both 27B rows accept **PNG/JPEG image input** in browser chat and via the API when paired with the Qwen3-VL projector. In `/v1/chat/completions`, that means one local `image_url` data part, when `/v1/health` reports `vision_ready=true`.

- **Desktop:** the **Models** page downloads the projector automatically with either 27B model.
- **CLI:** place `Ternary-Bonsai-27B-mmproj-Q8_0.gguf` beside the model GGUF, or set `CAMELID_MMPROJ`, then run `camelid serve` normally.

Remote image URLs, multiple images, audio/video, vision-plus-tools, and Responses multimodal input all remain typed-unsupported.

## Distributed and experimental rows

**Two-Mac distributed (Gemma 4 12B and 26B-A4B).** Rows too large for one 16 GB host can be layer-sharded across two machines over TCP with `gemma4-master` / `gemma4-worker`. Distributed greedy output is asserted token-identical to single-node. This buys memory headroom, not throughput. Setup: [`docs/gemma4-two-mac-cluster.md`](https://github.com/timtoole02/Camelid/blob/main/docs/gemma4-two-mac-cluster.md).

**Ghost-MoE (Gemma 4 26B on one Mac).** An opt-in Metal lane repacks the routed experts into a paged `.cghost` artifact and keeps a bounded, persistent expert working set in unified memory — measured 17–20 tok/s steady-state decode on an M4. Replies on this lane are marked experimental with **no parity guarantee**. Setup and receipts: [`docs/runtime/ghost-mode.md`](https://github.com/timtoole02/Camelid/blob/main/docs/runtime/ghost-mode.md#ghost-moe-v2-gemma-4-26b-a4b).

**DiffusionGemma 26B-A4B** runs only through its own dedicated `camelid diffusion-gemma-chat` lane on a CPU-pure build — it is a discrete block-diffusion encoder-decoder, not an autoregressive model, so it cannot run on the normal serve path.

## Quantization formats

Quantization support is **per row, not per format**. A certified Q4_K_M row does not certify Q4_K_M generally.

| Format | Status |
|---|---|
| F32 / F16 / BF16 | Supported reference paths |
| `Q8_0` | The primary validated quantization across most supported rows |
| `Q4_0` / `Q5_0` | Engine dequant + GPU kernels exist; certified only in named non-LLaMA lanes (Gemma 4 QAT rows; Q5_0 inside the DiffusionGemma lane) |
| `Q4_K_M` / `Q5_K_M` / `Q3_K_M` | Parity-certified exact-row smoke for named rows only — `qwen3_4b_q4_k_m`, `llama_3_2_3b_instruct_q4_k_m`, `llama_3_2_3b_instruct_q5_k_m`, and the Ornith CUDA-resident `ornith_1_0_9b_q4_k_m` / `ornith_1_0_9b_q3_k_m` |
| `IQ4_XS` | One certified row (`llama3_2_1b_instruct_iq4_xs`), raw-completion smoke only; other IQ4_XS files load to the experimental lane with no parity claim |
| Prism `Q1_0` / `Q2_0-G128` / `PQ2_0` | The seven named Bonsai artifacts, on macOS Metal and Windows CUDA |
| `TQ2_0` (ternary) | One named row, CPU completion smoke only |
| `NVFP4` | Gemma 4 E4B pilot, Windows + macOS. A space/speed quant — measurably behind Q4_K on quality |
| Other IQ / other GGUF quants | Load-only where CPU dequant exists (Q4_1, Q5_1, Q2_K, Q8_K, IQ4_NL, TQ1_0); unverified, no parity claim |
| Unrecognized formats | **Fail closed** |

The authoritative per-format detail, with receipts, is the *Quantization formats* table in [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md).

---

Next: [[Compatibility & Evidence]] · [[Interfaces]] · [[Quick Start]]
