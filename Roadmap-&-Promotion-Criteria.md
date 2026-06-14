# Roadmap & Promotion Criteria

> What each non-supported row must satisfy before its support line can move, and how Camelid sequences that work. The plan of record is [`ROADMAP.md`](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md); promotion is governed by [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md).

**Contents**
- [Program posture](#program-posture)
- [The promotion-gate state machine](#the-promotion-gate-state-machine)
- [Promotion rules (all must hold)](#promotion-rules-all-must-hold)
- [What each non-supported row must satisfy](#what-each-non-supported-row-must-satisfy)
- [Now / Next / Later](#now--next--later)

## Program posture

Camelid is not pursuing breadth for its own sake — it widens claims only when it can defend them row by row. Current posture (mirroring `ROADMAP.md`):

- **Supported gates:** TinyLlama 1.1B Chat Q8_0 is the full verified gate; Llama 3.2 1B and Llama 3 8B have verified *bounded* support; Llama 3.2 3B is supported *exact-row smoke*. Mistral 7B v0.3, Qwen3 1.7B/0.6B, and the Gemma 4 rows carry their own exact-row claims.
- **Scope boundary:** the Llama claim is exact-row only — model version/size, Instruct variant, Q8_0 quant, loaded readiness, and the checked envelope all matter.
- **Performance posture:** Ubuntu x86 Q8 acceleration is **default-off** and evidence-gated — it does not widen support or promise user-visible speed.
- **Explicit non-claim:** no broad Llama 3-family support exists; neighbors are unsupported unless they have their own exact row + evidence.

## The promotion-gate state machine

A row moves through these states; it only advances when the gate's evidence exists. It can move back to fail-closed at any time if evidence regresses.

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
> A row never inherits a state from a neighbor. A 1B pass does not advance the 3B/8B rows; tokenizer parity does not advance generation; a first-token artifact does not advance longer-context correctness; a benchmark does not advance portability.

## Promotion rules (all must hold)

From `ROADMAP.md` — a row may move forward **only** when every one of these is true:

1. Runtime behavior works for the **exact** row being claimed.
2. Evidence is captured for the **exact** scope being promoted.
3. Documentation says exactly what the evidence supports and nothing broader.
4. `/api/capabilities` reflects the same boundary.
5. Frontend readiness / UI language reflects the same boundary.
6. Unsupported adjacent rows remain visibly unsupported.

Promotion evidence must update docs, API capability reporting, and frontend readiness **in the same change window**.

## What each non-supported row must satisfy

| Posture | Row | Minimum evidence before its support line moves |
|---|---|---|
| ⚪ | **Mixtral-8x7B-Instruct-v0.1 Q8_0** | Fix Gate 9A later-generation divergence; clear the continuation backend HTTP hang; then add API/WebUI/RSS/frontend readiness + long-context, broader-prompt, production-throughput, portability, repeated current-head, scrubbed-manifest, and checksum evidence. |
| 🟡 | **Qwen2.5-7B-Instruct Q8_0** | Exact source/SHA/license; Qwen architecture mapping; tokenizer/pre-tokenizer + ChatML/template fixtures; independent prompt-token references; bounded load/readiness; prompt-token parity; API/WebUI smoke; RSS/timing; scrubbed manifest; checksums. |
| 🟡 | **gemma-2-9b-it Q8_0** | Exact source/SHA/license; Gemma2 architecture/control-token/template proof; tokenizer fixtures; independent prompt-token references; bounded load/readiness; prompt-token parity; API/WebUI smoke; RSS/timing; scrubbed manifest; checksums. |
| 🟢→ | Supported Llama rows → **full support** | Model-native/larger context beyond checked packs, broader arbitrary/Jinja template coverage, production throughput, portability, and durable current-head bundles — the same normalized bar TinyLlama meets. |
| ⚫ | Gemma 4 26B-A4B **Q8_0** / 31B / MTP | Fit the memory envelope (or a new lane) and supply an oracle/acceptance contract. Currently fail-closed with named blockers. |
| ⚫ | DiffusionGemma 26B-A4B | Not promotable on an autoregressive engine — it is a discrete block-diffusion encoder-decoder ([recon](https://github.com/timtoole02/Camelid/blob/main/docs/recon/DIFFUSIONGEMMA_26B_A4B_RECON.md)). |
| ⚫ | New quantizations (Q4_0/Q5_0/Q4_K_M/…) | Real dequant/matmul support + loader/runtime tests + at least one row-specific real-model artifact per quant. Metadata parsing alone never promotes a quant. |

Owner-level missing-evidence detail per row is in [`FULL_SUPPORT_BLOCKER_MATRIX.md`](https://github.com/timtoole02/Camelid/blob/main/FULL_SUPPORT_BLOCKER_MATRIX.md).

## Now / Next / Later

From the `ROADMAP.md` delivery sequence:

- **Now** — protect the supported lanes (TinyLlama gate; the bounded Llama rows; Mistral/Qwen3/Gemma 4 exact rows) and keep Mixtral fail-closed; keep Ubuntu x86 Q8 default-off; keep README/`COMPATIBILITY.md`/`STATUS.md`/`/api/capabilities`/frontend aligned.
- **Next** — close the active bring-up set as exact-row lanes (never family-wide); widen rows only when broader prompt/template + memory/perf + API + WebUI evidence all land; broaden quant support with tests + row-specific artifacts.
- **Later** — richer OpenAI API completeness, measured perf optimization after correctness, packaging/portability, broader model-family expansion, multi-model concurrency.

---

Next: [[Compatibility & Evidence]] · [[Contributing & Validation]]
