![Camelid](https://github.com/timtoole02/Camelid/raw/main/assets/camelid-banner.png)

[![CI](https://github.com/timtoole02/Camelid/actions/workflows/ci.yml/badge.svg)](https://github.com/timtoole02/Camelid/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/timtoole02/Camelid?display_name=tag)](https://github.com/timtoole02/Camelid/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/timtoole02/Camelid/blob/main/LICENSE)
![Language: Rust](https://img.shields.io/badge/language-Rust-orange.svg)
![Platforms: Windows · macOS · Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-64748b.svg)

> **Camelid runs supported GGUF language and vision models locally with a Rust-native engine.** Desktop app, browser chat, terminal UI, and an OpenAI-compatible API — all backed by the same single binary. No Python, Node.js, or Docker at runtime.

Camelid's tokenizer, GGUF loader, CPU kernels, Metal path, and CUDA path are all implemented in this repository. Model inference runs on your hardware.

What makes Camelid unusual is the second half of the sentence: it supports **exact model files at exact quantizations**, each validated token-for-token against a pinned llama.cpp reference. Blocked files and request shapes return typed errors. Explicitly admitted runnable rows can be used with disclosed reference-output differences; they do not inherit verified support.

## Install

**Windows 10/11 (x86_64)** — signed per-user install, CUDA runtime bundled:

```powershell
irm https://raw.githubusercontent.com/timtoole02/Camelid/main/scripts/get-desktop-windows.ps1 | iex
```

**macOS 12+ (Apple Silicon)** — installs to `/Applications`; re-run to update:

```bash
curl -fsSL https://raw.githubusercontent.com/timtoole02/Camelid/main/scripts/get-desktop-macos.sh | bash
```

Prefer the command line, or on Linux? Grab an engine archive from the [latest release](https://github.com/timtoole02/Camelid/releases/latest) and:

```bash
camelid pull 3b_instruct_q8
camelid serve --model models/Llama-3.2-3B-Instruct-Q8_0.gguf
```

Full detail in **[[Quick Start]]** and **[[Installation & Platforms]]**.

## Ways to use it

| Interface | Start it with | Best for |
|---|---|---|
| **Desktop app** | Install from above | Native app, bundled engine, Models page |
| **Browser chat** | `camelid serve --model <gguf>` | Everyday local chat at `127.0.0.1:8181` |
| **Terminal UI** | `camelid chat` | Shell and SSH workflows |
| **HTTP API** | `camelid serve` | OpenAI-compatible integration |
| **Code in Chat** | Choose **Code** in the local web UI | Project edits, approved commands, checks, and Undo |
| **Agent mode** | `camelid chat --agent --model <gguf>` | Approval-gated tools in a repository |
| **Workspace** (preview) | **Workspace** in the web UI | Read-only analysis of a local folder |

See **[[Interfaces]]** for what each one does and where its boundaries are.

## Platform and acceleration

| Platform | Distribution | Acceleration |
|---|---|---|
| Windows x86_64 | Desktop installer, portable app, engine archive | CUDA on validated paths; CPU fallback |
| macOS Apple Silicon | Desktop DMG, engine archive | Metal and CPU |
| Linux x86_64 | Engine archive | CUDA compiled in; CPU fallback |

Acceleration claims are row- and configuration-specific — a GPU lane is validated per model row, per recorded GPU. See [[Compatibility & Evidence]] before relying on a particular GPU/model/quant combination.

## Models

`camelid pull` lists the curated catalog in your installed build. It includes supported exact rows, runnable rows with disclosed numerical variance, and experimental or validation-pending downloads.

Good starting points:

| Goal | Model | Pull ID |
|---|---|---|
| Smallest end-to-end test (~1.2 GB) | TinyLlama 1.1B Chat Q8_0 | `tinyllama` |
| **Recommended first model** | Llama 3.2 3B Instruct Q8_0 | `3b_instruct_q8` |
| Compact Windows CPU or tested M4 Metal chat | LFM2.5 2.6B Q8_0 | `lfm2_5_2_6b` |
| Local embeddings (CPU) | Nomic Embed Text v1.5 Q8_0 | `nomic` |
| Fits a 16 GB Apple Silicon Mac | Mistral 7B Instruct v0.3 Q8_0 | `mistral_7b_instruct_v0_3` |
| Reasoning and coding on a small budget | Qwen3 4B Q4_K_M | `qwen3_4b_q4` |
| Compact PrismML GPU model | Bonsai 4B Q1_0 | `bonsai_4b_q1` |
| Browser/API vision | Bonsai 27B Q1_0 | `bonsai_27b_q1` |
| Compact Windows CPU/CUDA text and image chat | Bonsai 2 2B PTQ1_0 | `ternary_bonsai_2_2b_ptq1_0` |

The full table, plus how pull IDs resolve, is in **[[Model Catalog]]**.

> [!IMPORTANT]
> **The catalog and the support ledger are different lists.** A catalog entry describes a download, not a guarantee that it fits, loads, or is supported on every host. Only the documented exact artifacts and execution paths carry a *validated* support claim. [[Model Catalog]] marks which is which; [[Compatibility & Evidence]] is the contract.

## Everyday workflows

- [[Chat Features]] — the Knowledge Library and collections, memory, voice dictation, project context, conversation files, connected tools, and file review.
- [[Code in Chat]] — coding sessions with exact edit and command approvals, helper activity, checks, and Undo.
- [[Remote Chat]] — browser chat from a phone or another computer over a private LAN or Tailscale.

## Two reading paths

**I want to use Camelid**

1. **[[Quick Start]]** — install, pull a model, first token.
2. **[[Installation & Platforms]]** — distributions, acceleration, building from source.
3. **[[Model Catalog]]** — what to download and how big it is.
4. **[[Interfaces]]** — desktop, browser, terminal, agent, workspace.
5. **[[API Reference]]** — the OpenAI-compatible surface and everything else on the port.
6. **[[Configuration & Deployment]]** — flags, env vars, API keys, TLS, remote serving.

**I want to audit Camelid's claims**

1. **[[Compatibility & Evidence]]** — what "exact-row support" means and the live ledger.
2. **[[Reproducing Parity Audits]]** — run the same harnesses the project gates on.
3. **[[Architecture]]** — module boundaries, execution lanes, the inference path.
4. **[[Roadmap & Promotion Criteria]]** — what a row must satisfy before its claim moves.
5. **[[Contributing & Validation]]** — the validation gate and the naming/credit rules.

## Source-of-truth docs

This wiki summarizes the repository documentation. Last synchronized on **2026-11-11** against [main at `68d6c70`](https://github.com/timtoole02/Camelid/commit/68d6c70fedbc6053dca5eb5e163dccac1590756a) (v0.8.1). Installed releases may differ. Where content overlaps [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md), this wiki summarizes and links and should be checked against the current row before relying on a claim. **If this wiki and `COMPATIBILITY.md` ever disagree, `COMPATIBILITY.md` wins.**

- [README](https://github.com/timtoole02/Camelid/blob/main/README.md) · [COMPATIBILITY.md](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md) (authoritative) · [STATUS.md](https://github.com/timtoole02/Camelid/blob/main/docs/reference/STATUS.md) · [ROADMAP.md](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md)
- [DOCS.md](https://github.com/timtoole02/Camelid/blob/main/DOCS.md) (documentation index) · [CONFIGURATION.md](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md) · [ARCHITECTURE.md](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/ARCHITECTURE.md)
- [RECEIPTS.md](https://github.com/timtoole02/Camelid/blob/main/docs/reference/RECEIPTS.md) · [BENCHMARKS.md](https://github.com/timtoole02/Camelid/blob/main/docs/benchmarks/BENCHMARKS.md) · [SUPPORT_MATRIX_v0.1.md](https://github.com/timtoole02/Camelid/blob/main/docs/reference/SUPPORT_MATRIX_v0.1.md)

> [!IMPORTANT]
> **Naming:** the crate, binary, and command are all `camelid` (env vars `CAMELID_*`). Use current Camelid branding throughout public documentation — see decision [D2](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/DECISIONS.md).

> [!NOTE]
> **Credit:** Camelid's tokenizer, reference compatibility layouts, and parity baselines are checked against [`llama.cpp`](https://github.com/ggml-org/llama.cpp) (© 2023–2026 The ggml authors, MIT). Camelid keeps its own Rust-native codebase while crediting the `ggml` ecosystem.
