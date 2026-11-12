# Roadmap & Promotion Criteria

Camelid widens support through exact-artifact evidence. The [repository roadmap](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md) supplies sequencing; [COMPATIBILITY.md](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md), current row receipts, and [status](https://github.com/timtoole02/Camelid/blob/main/docs/reference/STATUS.md) supply the support boundary. Older planning bullets can lag later receipts and should not override them.

## Current priorities

Preserve supported exact rows across the API, model readiness, UI wording, and documentation. TinyLlama keeps its runtime admission label, but its full current-gate support is on hold until the gate is re-run against the model's own SentencePiece tokenizer reference adopted on 2026-10-03; its earlier llama.cpp receipts are historical. The bounded Llama rows, exact-row smoke lanes, embedding lane, and supported vision artifacts each retain their own limits.

LFM2.5 2.6B Q8_0 has narrow Windows CPU and tested M4 Metal support. Phi-3-mini Q8_0 has Windows CPU-reference smoke support. They should no longer be described using their older unpromoted/HOLD status, but their receipts do not establish broader context, tools, or portability.

Runnable Phase 2 models with disclosed numerical variance remain usable with an amber warning. Closing the oracle differences is separate from making the download/load/chat workflow usable. CUDA batching and two-main-model residency are now implemented opt-ins with a narrow recorded hardware/model envelope; they are not a blanket future feature or general concurrency claim.

## Shipped since September

Each item below carries its own evidence boundary; none widens another row's support.

- **Bonsai 2 Windows qualification (2026-10-16).** The four official 2B/4B/9B/27B `PTQ1_0` packs and their Q8_0 vision projectors are supported on Windows x86_64 CPU and CUDA. Apple Silicon and extended context are not qualified. See [docs/BONSAI2.md](https://github.com/timtoole02/Camelid/blob/main/docs/BONSAI2.md) and the [Q8 CUDA manifest](https://github.com/timtoole02/Camelid/blob/main/qa/bonsai2/cuda-q8/manifest.json).
- **CUDA session KV cache.** The CUDA resident engine now records decoded rows, so a follow-up chat turn reuses the conversation's KV instead of re-prefilling the model's previous reply.
- **CUDA min-p sampling (opt-in).** `CAMELID_CUDA_MIN_P_SAMPLING=1` enables a resident min-p sampling tail; it is off by default and qualified only for the tested GPU, model, and configuration. See [docs/CUDA_MIN_P_SAMPLING.md](https://github.com/timtoole02/Camelid/blob/main/docs/CUDA_MIN_P_SAMPLING.md).
- **CUDA decode correctness fixes.** Q1 decode now uses the correct byte-permutation semantics, and batched attention sizes its score buffer to the actual prefill batch. The same change added cooperative integer-dot K-quant/IQ4_XS decode kernels plus process-level opt-ins (CUDA graphs, multirow Q8 kernels, a dense Q8 CPU-prefix/GPU-suffix split). The opt-ins remain experimental, and no support tier moved. Bonsai 2's default CUDA projection separately moved to Q8 activations with integer contractions, checked in its own qualification. See [CUDA decode optimization controls](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md#cuda-decode-optimization-controls).
- **Knowledge Library.** Persistent documents and named collections for chats and projects, with search by meaning indexed on CUDA and Apple Silicon Metal (the CPU encoder remains the reference). See [document search by meaning](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md#document-search-by-meaning).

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

## What remains to be proved

| Area | Next evidence boundary |
|---|---|
| Bounded Llama support | Model-native context, broader templates, repeatable current-head parity/API/WebUI, memory, throughput, and portability evidence for each exact artifact. |
| LFM2.5 2.6B Q8_0 | Context above 512, sampling, tools, CUDA, other Apple hardware, and additional artifacts require independent qualification. |
| Phi-3-mini Q8_0 | Broader context, performance, tools, macOS, Linux, and neighboring artifacts remain outside the Windows smoke receipt. |
| TinyLlama 1.1B Chat Q8_0 | Re-run tokenizer/template, generation parity, 512-context, API/WebUI/SSE, CPU/GPU determinism, and RSS/perf against the model-tokenizer reference ([checklist](https://github.com/timtoole02/Camelid/blob/main/docs/reference/STATUS.md#tinyllama-11b-chat-q8_0)). |
| Bonsai 2: Apple Silicon / larger context | Qualify the four `PTQ1_0` packs on Apple Silicon separately, and check context windows beyond the 1,044-token recall receipt. The Windows CPU/CUDA result certifies neither. |
| Mixtral Q8_0 | Resolve later-generation divergence and the continuation HTTP hang before API/WebUI/RSS/frontend promotion. |
| Mistral Nemo / Qwen3 14B / DeepSeek R1 0528 rows | Close each row's recorded backend, oracle, template, and API gaps; download availability is not support. |
| Gemma 4 12B QAT and experimental Ghost-MoE | Keep single-Mac runtime availability separate from parity-certified promotion and from distributed Q8_0 evidence. |
| BitNet I2_S | Exact Microsoft-reference tokenizer/output or embedding-vector evidence, bounded checks, and resolution of pooling metadata/model-card differences. |
| More embedding rows | Separate encoder, artifact, quantization, dimension, reranking, and device evidence. |
| Code and connected tools | Keep deterministic lifecycle/UI checks separate from live exact-model tool-quality receipts. |

Use [[Compatibility & Evidence]] for the current summary and the [historical blocker matrix](https://github.com/timtoole02/Camelid/blob/main/docs/archive/campaigns/FULL_SUPPORT_BLOCKER_MATRIX.md) only with its date and later receipts in view.

## Non-goals

Family-wide support, unvalidated quantization breadth, and portable throughput claims do not follow from an implementation or one successful run. Performance changes must retain the documented correctness boundary or explicitly disclose a changed one.

---

Next: [[Compatibility & Evidence]] · [[Reproducing Parity Audits]] · [[Contributing & Validation]]
