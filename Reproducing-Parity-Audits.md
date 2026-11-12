# Reproducing Parity Audits

> Run the same harnesses Camelid uses to gate support — chat parity against a reference `llama-server`, the output-projection guardrail, the readiness and edge-prompt gates — plus the built-in `verify` commands. Scripts live in [`scripts/`](https://github.com/timtoole02/Camelid/tree/main/scripts).

**Contents**

- [Prerequisites](#prerequisites)
- [1. Chat parity (TinyLlama)](#1-chat-parity-tinyllama)
- [2. Built-in verification](#2-built-in-verification)
- [3. Parity receipts](#3-parity-receipts)
- [4. Output-projection layout](#4-output-projection-layout)
- [5. Readiness and inventory gates](#5-readiness-and-inventory-gates)
- [6. Edge-prompt gate](#6-edge-prompt-gate)
- [The full harness set](#the-full-harness-set)

> [!NOTE]
> These harnesses *produce* evidence; they do not *promote* support. A green run on a new row does not make it supported until docs, `/api/capabilities`, and the frontend move together — see [[Roadmap & Promotion Criteria]].

## Prerequisites

- A release build: `cargo build --release --locked --bin camelid` (binary at `./target/release/camelid`).
- A reference `llama-server` from llama.cpp, running on the **same GGUF bytes**. Camelid checks itself *against* llama.cpp — that is the whole point of the exercise.
- Node.js (the harnesses are `.mjs`).

> [!IMPORTANT]
> **Match the comparator.** Evidence bundles pin a specific llama.cpp commit — `5d56eff` for the macOS/Ubuntu Gemma 4 and Qwen3 bundles, `acd79d603` (`9632`) for the Windows bundles and several later rows. A run against a different reference build is a fresh comparison, not a reproduction of the recorded bundle. Each manifest records its comparator.

## 1. Chat parity (TinyLlama)

Compares Camelid against a reference `llama-server` on prompt tokens, generated token ids, and text. Start Camelid on `:8181` and `llama-server` on `:8183`, then:

> [!WARNING]
> **TinyLlama prompt tokens now intentionally differ from llama.cpp.** Since the 2026-10-03 tokenizer change, Camelid tokenizes this flat-score GGUF by merge rank and checks it against TinyLlama's own SentencePiece `tokenizer.model`, not against llama.cpp's tokenizer. Expect `--require-prompt-match` to fail on affected prompts, and treat the pass signals below as the historical llama.cpp-era result. The model-tokenizer reference is reproduced with [`scripts/gen-tinyllama-sentencepiece-reference.py`](https://github.com/timtoole02/Camelid/blob/main/scripts/gen-tinyllama-sentencepiece-reference.py) (`--check` fails if the committed fixture differs; needs `sentencepiece` and `huggingface_hub`). TinyLlama's full-gate refresh is still pending; see the [STATUS checklist](https://github.com/timtoole02/Camelid/blob/main/docs/reference/STATUS.md#tinyllama-11b-chat-q8_0).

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

**Pass signals** (historical, recorded against the llama.cpp tokenizer):
- the process exits `0`;
- the diagnostics report `first_divergent_token_index` of `-1` (no divergence);
- first generated token `29907` / `"C"`; the 5-token continuation is `[29907, 13946, 368, 29991, 2266]` / `"Certainly! Here"`.

A non-`-1` index is the first token position where Camelid and the reference disagree. Add `--diagnostics-out report.json` to capture the full diff, or `--emit-receipt receipt.json` to seal a parity receipt.

Most harnesses accept `--require-prompt-match --require-generated-match` to turn any divergence into a non-zero exit.

## 2. Built-in verification

Camelid ships verification as first-class subcommands — no Node, no reference server:

```bash
camelid verify models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf
```

Replays a deterministic request against an exact-hash profile and emits a digest-sealed report (defaults to `<model-stem>.verify.json`). Verification **abstains** when no exact-hash profile exists for that file — an honest "I have nothing pinned for this artifact" rather than a guess.

> [!NOTE]
> A pass proves **one request for one exact file**. It is not a broad support claim.

## 3. Parity receipts

A receipt is a sealed, independently re-verifiable record of a single run. Request one inline:

```bash
curl -s http://127.0.0.1:8181/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "tinyllama-q8", "messages": [{"role":"user","content":"hello"}],
       "max_tokens": 50, "temperature": 0, "camelid_receipt": true}'
```

Then check it on any machine:

```bash
camelid verify-receipt receipt.json --gguf models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf
```

The GGUF's SHA-256 must match the one the receipt names. Agent-family receipts need no GGUF. Sampled (non-greedy) runs are stamped `reproducible: false`. A verified receipt changes no support claim. Full contract: [`RECEIPTS.md`](https://github.com/timtoole02/Camelid/blob/main/docs/reference/RECEIPTS.md).

## 4. Output-projection layout

Validates the `output.weight` GGUF storage row size/stride and the **token-major vs descriptor-column** interpretation — the protected correctness guardrail described in [[Architecture]].

```bash
node scripts/check-output-projection-layout.mjs \
  --tensor-dump path/to/tensor-dump.json \
  --hidden 2048 --vocab 32000 \
  --json-out projection-report.json
```

**Pass signal:** `output_projection_layout_ok=true`. On failure the script prints `first_failure=<path>` with `expected=` / `actual=`. For TinyLlama this returns `gguf_dimensions=[2048,32000]` and `storage_row_stride_bytes=2176`, byte-for-byte identical across macOS, Linux, Windows, and ARM.

## 5. Readiness and inventory gates

**Inventory.** Scans local GGUF roots *without loading models*, dedupes overlapping roots, maps files back to `SMALL_MODEL_CANDIDATES.json`, and labels size/family/tokenizer/quant — so a filename never silently promotes support.

```bash
node scripts/small-model-inventory.mjs \
  --manifest SMALL_MODEL_CANDIDATES.json \
  --max-depth 5 \
  --markdown-out inventory.md
```

**Readiness.** Classifies each manifest row against an eager-materialization memory budget using `camelid inspect`, so oversized rows are flagged before any generation attempt.

```bash
node scripts/small-model-readiness.mjs \
  --manifest SMALL_MODEL_CANDIDATES.json \
  --inspect-bin ./target/release/camelid \
  --markdown-out readiness.md
```

**Pass signal:** supported small rows classify as `load_and_generation_candidate`; oversized rows (an 8B eager-load, say) classify `metadata_load_only_budget_blocked`. Tune with `--budget <bytes>`.

## 6. Edge-prompt gate

Turns an edge-prompt audit artifact directory into a pass/fail gate report — prompt alignment, exact-match-until-stop, fixed length.

```bash
node scripts/edge-prompt-gate-report.mjs \
  --artifact-dir target/edge-prompt-audit-fixed-... \
  --fixed-length 50 \
  --out gate-report.json
```

**Pass signals:** `prompt_alignment_gate=pass`, `exact_match_until_stop_gate=pass`, `fixed_length_gate=pass`, and per extra case `first_divergent_generated_token_index=-1`.

## The full harness set

| Script | Row / purpose |
|---|---|
| `chat-parity-tinyllama.mjs` | TinyLlama 1.1B Chat Q8_0 — llama.cpp chat parity (prompt tokens now differ by design; see §1) |
| `chat-parity-llama3.mjs` | Llama 3.2 1B / 3B, Llama 3 8B (compact-header) |
| `chat-parity-mistral.mjs` | Mistral 7B Instruct v0.3 Q8_0 |
| `chat-parity-qwen3.mjs` | Qwen3 dense rows (ChatML, thinking-disabled) |
| `chat-parity-qwen3-kquant.mjs` | Qwen3 K-quant rows |
| `chat-parity-qwen3-twophase.mjs` | Two-phase capture-oracle-then-compare, for rows too large to run both engines at once |
| `chat-parity-gemma3.mjs` | Gemma 3 1B-It Q8_0 |
| `chat-parity-phi3.mjs` | Phi-3-mini |
| `chat-parity-mixtral.mjs` | Mixtral (active validation) |
| `prism-chat-vision-parity.mjs` · `prism-cpu-parity.sh` | PrismML Bonsai, including the 27B vision path |
| `dg-tokenizer-parity.sh` · `dg-encoder-parity.sh` · `dg-decode-parity.sh` · `dg-quant-parity.sh` | DiffusionGemma lane |
| `capture-lfm2-parity-fixtures.mjs` | LFM2 fixtures |
| `tokenizer-parity-tinyllama.mjs` · `llama3-tokenizer-reference.mjs` | Tokenizer id references |
| `check-output-projection-layout.mjs` | `output.weight` layout guardrail |
| `check-cuda-prefill-parity-gate.mjs` | CUDA prefill parity gate |
| `verify-release-checksums.mjs` | Release artifact checksums |

The committed bundles these reproduce live under [`qa/evidence-bundles/`](https://github.com/timtoole02/Camelid/tree/main/qa/evidence-bundles), each with a manifest, capability snapshot, parity JSON, and `SHA256SUMS`. See [[Compatibility & Evidence]] for the per-row anchors, and [`PARITY.md`](https://github.com/timtoole02/Camelid/blob/main/docs/benchmarks/PARITY.md) for the proof map.

Cross-runtime determinism, agreement, and provability methodology is in [`docs/CONFORMANCE.md`](https://github.com/timtoole02/Camelid/blob/main/docs/CONFORMANCE.md).

---

Next: [[Compatibility & Evidence]] · [[Contributing & Validation]] · [[Architecture]]
