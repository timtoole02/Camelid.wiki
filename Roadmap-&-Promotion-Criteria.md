# Roadmap & Promotion Criteria

> How a row's support claim moves, what evidence each move requires, and where the project is heading. The plan of record is [`ROADMAP.md`](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md); promotion is governed by [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md).

**Contents**
- [Program posture](#program-posture)
- [The promotion-gate state machine](#the-promotion-gate-state-machine)
- [Promotion rules](#promotion-rules)
- [The status-promotion checklist](#the-status-promotion-checklist)
- [What each open row needs](#what-each-open-row-needs)
- [Now / Next / Later](#now--next--later)
- [Non-goals](#non-goals)

> [!NOTE]
> `ROADMAP.md` carries a "last updated" date of **2026-05-31**, and several lanes have shipped since — Windows CUDA, the K-quant and i-quant rows, PrismML Bonsai and vision, LFM2, the fabric proxy, the desktop app, embeddings/reranking, and the Responses API among them. Treat the *sequencing rules and promotion gate* below as current, and read [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md) and [`STATUS.md`](https://github.com/timtoole02/Camelid/blob/main/STATUS.md) for current posture.

## Program posture

Camelid does not pursue breadth for its own sake — it widens claims only when it can defend them row by row.

- **The gate.** TinyLlama 1.1B Chat Q8_0 remains the one full verified gate. Llama 3.2 1B and Llama 3 8B Q8_0 have verified *bounded* support; Llama 3.2 3B Q8_0 is supported exact-row smoke on an anchored ladder.
- **Breadth since then** has come as individually-evidenced exact rows, not families: Mistral, four dense Qwen3 rows, Ornith/`qwen35`, Gemma 3 and Gemma 4, seven PrismML Bonsai artifacts, and a handful of certified K-quant and i-quant requants.
- **Scope boundary.** Every one of those is exact-row only. No broad Llama, Qwen, or Gemma family lane exists.
- **Performance posture.** Acceleration lanes are evidence-gated and often default-off. A speed result never widens support and never promises user-visible throughput.

## The promotion-gate state machine

A row advances only when the gate's evidence exists, and can fall back to fail-closed at any time if evidence regresses.

```mermaid
stateDiagram-v2
    [*] --> Candidate
    Candidate --> Groundwork: source/SHA/license + arch & tokenizer mapping
    Groundwork --> EvidenceOnly: tokenizer/template fixtures + prompt-token parity
    EvidenceOnly --> ExactRowSmoke: 1/5/50-token token+text parity<br/>+ API/WebUI smoke + scrubbed bundle
    ExactRowSmoke --> VerifiedBounded: checked context packs<br/>+ RSS/perf + repeated current-head evidence
    VerifiedBounded --> FullSupport: model-native context + production throughput<br/>+ portability + broader templates
    EvidenceOnly --> FailClosed: divergence / unresolved blocker
    ExactRowSmoke --> FailClosed: regression
    FailClosed --> EvidenceOnly: blocker fixed + re-run
    note right of Candidate
        🟡 Acceptance target
    end note
    note right of EvidenceOnly
        ⚪ Evidence-only
    end note
    note right of ExactRowSmoke
        🟢 Supported (smoke)
    end note
```

> [!WARNING]
> A row never inherits a state from a neighbor. A 1B pass does not advance the 3B/8B rows; a Q8_0 pass does not advance the same model's Q4_K_M requant; tokenizer parity does not advance generation; a first-token artifact does not advance longer-context correctness; a benchmark does not advance portability; and one GPU's parity does not advance another's.

## Promotion rules

From `ROADMAP.md` — a row may move forward **only** when every one of these is true:

1. Runtime behavior works for the **exact** row being claimed.
2. Evidence is captured for the **exact** scope being promoted.
3. Documentation says exactly what the evidence supports and nothing broader.
4. `/api/capabilities` reflects the same boundary.
5. Frontend readiness / UI language reflects the same boundary.
6. Unsupported adjacent rows remain visibly unsupported.

Promotion evidence must update docs, API capability reporting, and frontend readiness **in the same change window**.

## The status-promotion checklist

Before any row moves from planned or blocked to supported, `COMPATIBILITY.md` requires all of the following for that exact target, quantization, API lane, and context bucket:

- A typed capability or unsupported-state change in `/api/capabilities`, with matching documentation.
- A reproducible command or test, plus an artifact path recorded in `STATUS.md`.
- Independent reference or parity evidence whenever the claim concerns tokenizer IDs, generated tokens/text, sampling, or context behavior.
- Memory/performance evidence that clearly distinguishes retained quantized weights, avoided `f32` materialization, bounded activation/output buffers, and any optimized-kernel determinism guardrail.

## What each open row needs

| Posture | Row | Minimum evidence before its support line moves |
|---|---|---|
| ⚪ | **Mixtral-8x7B-Instruct-v0.1 Q8_0** | Fix the Gate 9A later-generation divergence; clear the continuation backend HTTP hang; then add API/WebUI/RSS/frontend readiness plus long-context, broader-prompt, throughput, portability, repeated current-head, scrubbed-manifest, and checksum evidence. |
| ⚪ | **LFM2.5-2.6B Q8_0** | First `lfm2` row, active validation. Needs the full exact-row parity and API/WebUI battery before promotion. |
| ⚪ | **Gemma 4 12B-It Q8_0** · **26B-A4B QAT Q4_0** | Currently two-Mac distributed active validation only. Promotion needs single-node viability or an accepted distributed-lane support definition, plus the standard battery. |
| 🟡 | **Qwen2.5-7B-Instruct Q8_0** | Exact source/SHA/license; architecture mapping; tokenizer/pre-tokenizer + ChatML fixtures; independent prompt-token references; bounded load/readiness; prompt-token parity; API/WebUI smoke; RSS/timing; scrubbed manifest; checksums. |
| 🟡 | **gemma-2-9b-it Q8_0** | Same battery, plus Gemma2 architecture/control-token/template proof. |
| 🟢→ | Supported Llama rows → **full support** | Model-native/larger context beyond the checked packs, broader arbitrary/Jinja template coverage, production throughput, portability, and durable current-head bundles — the normalized bar TinyLlama meets. For Llama 3.2 3B specifically, re-anchoring the May-era API/WebUI, template-shape, and perf/RSS evidence families to the canonical GGUF. |
| ⚫ | Gemma 4 26B-A4B **Q8_0** / 31B / MTP | Fit the memory envelope (or define a new lane) and supply an oracle/acceptance contract. Currently fail-closed with named blockers. |
| ⚫ | New quantizations | Real dequant/matmul support, loader/runtime tests, and at least one row-specific real-model parity artifact **per quant**. Metadata parsing alone never promotes a quant. |
| ⚫ | Windows/Linux agent live-lane | macOS is the live-lane-evidenced host for agent mode; Windows and Linux are CI-validated only and need their own transcripts. |

Owner-level missing-evidence detail per row is in [`FULL_SUPPORT_BLOCKER_MATRIX.md`](https://github.com/timtoole02/Camelid/blob/main/FULL_SUPPORT_BLOCKER_MATRIX.md).

## Now / Next / Later

From the `ROADMAP.md` delivery sequence:

**Now** — protect the supported lanes and clear the next blocker before widening claims. Protect the TinyLlama gate, the bounded Llama rows, and the Mistral exact row across every support surface. Keep Mixtral fail-closed. Keep Ubuntu x86 Q8 acceleration default-off until route hit, parity, repeated same-host timing, and whole-model impact are proven. Keep README, `COMPATIBILITY.md`, `STATUS.md`, `/api/capabilities`, and frontend readiness aligned.

**Next** — promote only what can be defended row by row. Close the active bring-up set as exact-row lanes, never family-wide. Widen a row beyond exact-row smoke only when broader prompt/chat-template, memory/performance, API, and WebUI evidence all land. Broaden quantization support with tests, docs, and per-quant exact-row evidence. Extend correctness checks into longer prompt and context buckets.

**Later** — broaden the product surface only after correctness and release discipline are stable: richer OpenAI API completeness, measured performance work *after* correctness gates, packaging and portability on non-primary platforms, broader model-family expansion, and first-class **multi-model concurrency** so Camelid can keep several models loaded at once for agent workloads.

## Non-goals

Camelid explicitly does not chase family-wide support claims, unvalidated quantization breadth, or throughput numbers ahead of correctness. See the *Non-goals* section of [`ROADMAP.md`](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md).

---

Next: [[Compatibility & Evidence]] · [[Reproducing Parity Audits]] · [[Contributing & Validation]]
