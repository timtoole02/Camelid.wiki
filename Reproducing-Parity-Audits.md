# Reproducing Parity Audits

> Run the same harnesses Camelid uses to gate support — chat parity vs a reference `llama-server`, the output-projection layout check, the local model inventory, the readiness gate, and the edge-prompt gate — and check their pass signals. Scripts live in [`scripts/`](https://github.com/timtoole02/Camelid/tree/main/scripts).

**Contents**
- [Prerequisites](#prerequisites)
- [1. Chat parity (TinyLlama)](#1-chat-parity-tinyllama)
- [2. Output-projection layout](#2-output-projection-layout)
- [3. Small-model inventory](#3-small-model-inventory)
- [4. Readiness gate](#4-readiness-gate)
- [5. Edge-prompt gate](#5-edge-prompt-gate)
- [Other parity harnesses](#other-parity-harnesses)

> [!NOTE]
> These harnesses *produce* evidence; they do not *promote* support. A green run on a new row does not make it supported until docs, `/api/capabilities`, and the frontend move together (see [[Roadmap & Promotion Criteria]]).

## Prerequisites

- A release build: `cargo build --release` (binary at `./target/release/camelid`).
- A reference `llama-server` (from llama.cpp) on the **same** GGUF bytes for parity comparisons — Camelid checks itself *against* llama.cpp.
- Node.js (the harnesses are `.mjs`).

## 1. Chat parity (TinyLlama)

Compares Camelid against a reference `llama-server` on prompt tokens, generated token ids, and text. Start Camelid on `:8181` and `llama-server` on `:8183`, then:

```bash
node scripts/chat-parity-tinyllama.mjs \
  --backend http://127.0.0.1:8181 \
  --llama-url http://127.0.0.1:8183 \
  --model models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf \
  --model-id tinyllama-q8 \
  --message hello \
  --max-tokens 50 \
  --require-prompt-match --require-generated-match
```

**Pass signals:**
- process exits `0`;
- the diagnostics report `first_divergent_token_index` of `-1` (no divergence);
- first generated token `29907` / `"C"`; 5-token continuation `[29907, 13946, 368, 29991, 2266]` / `"Certainly! Here"`.

A non-`-1` index is the first token position where Camelid and the reference disagree. Add `--diagnostics-out report.json` to capture the full diff, or `--emit-receipt receipt.json` to seal a [parity receipt](https://github.com/timtoole02/Camelid/blob/main/RECEIPTS.md).

> [!NOTE]
> Sibling harnesses exist for other rows — `chat-parity-llama3.mjs`, `chat-parity-mistral.mjs`, `chat-parity-qwen3.mjs`, `tokenizer-parity-tinyllama.mjs` — with the same flag shape. See [below](#other-parity-harnesses).

## 2. Output-projection layout

Validates the `output.weight` GGUF storage row size/stride and the **token-major vs descriptor-column** interpretation — the protected correctness guardrail described in [[Architecture]].

```bash
node scripts/check-output-projection-layout.mjs \
  --tensor-dump path/to/tensor-dump.json \
  --hidden 2048 --vocab 32000 \
  --json-out projection-report.json
```

**Pass signal:** `output_projection_layout_ok=true`. On failure the script prints `first_failure=<path>` with `expected=` / `actual=`.

## 3. Small-model inventory

Scans local GGUF roots **without loading models**, dedupes overlapping roots, maps files back to `SMALL_MODEL_CANDIDATES.json`, and labels size/family/tokenizer/quant — so a filename never silently promotes support.

```bash
node scripts/small-model-inventory.mjs \
  --manifest SMALL_MODEL_CANDIDATES.json \
  --max-depth 5 \
  --markdown-out inventory.md
```

**Output:** a JSON report (and optional Markdown) listing discovered GGUFs and the safe next action per row. Add `--root <dir>` to scan extra roots.

## 4. Readiness gate

Classifies each manifest row against an eager-materialization memory budget using `camelid inspect`, so oversized rows are flagged before any generation attempt.

```bash
node scripts/small-model-readiness.mjs \
  --manifest SMALL_MODEL_CANDIDATES.json \
  --inspect-bin ./target/release/camelid \
  --markdown-out readiness.md
```

**Pass signal:** supported small rows classify as `load_and_generation_candidate`; oversized rows (e.g. 8B eager-load) classify `metadata_load_only_budget_blocked`. Tune with `--budget <bytes>`.

## 5. Edge-prompt gate

Turns an edge-prompt audit artifact directory into a pass/fail gate report (prompt alignment, exact-match-until-stop, fixed-length).

```bash
node scripts/edge-prompt-gate-report.mjs \
  --artifact-dir target/edge-prompt-audit-fixed-... \
  --fixed-length 50 \
  --out gate-report.json
```

**Pass signals:**
- `prompt_alignment_gate=pass`
- `exact_match_until_stop_gate=pass`
- `fixed_length_gate=pass`
- per extra case: `first_divergent_generated_token_index=-1`

## Other parity harnesses

| Script | Row |
|---|---|
| `scripts/chat-parity-tinyllama.mjs` | TinyLlama 1.1B Chat Q8_0 |
| `scripts/chat-parity-llama3.mjs` | Llama 3.2 1B / 3B, Llama 3 8B (compact-header) |
| `scripts/chat-parity-mistral.mjs` | Mistral 7B Instruct v0.3 Q8_0 |
| `scripts/chat-parity-qwen3.mjs` | Qwen3 1.7B / 0.6B (ChatML, thinking-disabled) |
| `scripts/tokenizer-parity-tinyllama.mjs` | TinyLlama tokenizer ids |
| `scripts/check-output-projection-layout.mjs` | `output.weight` layout guardrail |

Most harnesses accept `--require-prompt-match --require-generated-match` to make any divergence a non-zero exit. The committed bundles these reproduce live under [`qa/evidence-bundles/`](https://github.com/timtoole02/Camelid/tree/main/qa/evidence-bundles) — see [[Compatibility & Evidence]] for the per-row anchors, and [`PARITY.md`](https://github.com/timtoole02/Camelid/blob/main/docs/benchmarks/PARITY.md) for the proof map.

---

Next: [[Compatibility & Evidence]] · [[Contributing & Validation]]
