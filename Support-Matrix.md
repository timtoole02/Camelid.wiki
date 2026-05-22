# Support Matrix

Camelid's support boundary is intentionally narrow. Support is exact-row only: model version, size, Instruct variant, quantization, runtime readiness, API behavior, frontend readiness, and validation evidence all matter.

## Current Public Contract

| Exact row | Public status | Green evidence today | Boundary |
| --- | --- | --- | --- |
| TinyLlama 1.1B Chat Q8_0 | Verified support | End-to-end generation, broader five-prompt/50-token parity, template-shape checks, bounded 512-context coverage, API/WebUI alignment, RSS/perf sampling. | No neighboring TinyLlama variants or other quants. |
| Llama 3.2 1B Instruct Q8_0 | Verified bounded support | Load, completions, chat completions, WebUI validation, compact/broader parity, exact-row metadata-Jinja row-template checks, template-shape checks, unique-chat perf/RSS sampling, checked 512/1024/2048/4096/8192 context packs. | No broader arbitrary-template, production-throughput, portability, neighboring-row, or broad/full-family claim. |
| Llama 3.2 3B Instruct Q8_0 | Supported exact-row smoke | Canonical API/WebUI support-gate refresh, compact/broader 50-token parity, five-prompt API smoke, row-scoped template evidence, bounded unique-chat perf/RSS, checked 512/1024/2048 context packs, opt-in parallel Q8 first-token direction probe. | No larger-context, production-throughput, portability, neighboring-row, or broad-family claim. |
| Llama 3 8B Instruct Q8_0 | Verified bounded support | Compact and broader parity, API/WebUI validation, checked 512/1024/2048 context packs, compact chat-template-shape evidence, bounded memory evidence, structured RSS/Q8 read counters, lazy-Q8 hot-path measurements. | No model-native/larger context beyond checked packs, arbitrary templates, production-throughput, portability, neighboring-row, or broad 8B/Llama-family claim. |
| Mistral-7B-Instruct-v0.3.Q8_0.gguf | Active validation, not supported yet | Tokenizer/template, 1-token generation, broader five-prompt/50-token parity, bounded 512/1024/2048, checked 4096/8192 context evidence, fail-closed API/WebUI/RSS evidence. | Explicit contract promotion is still required before support language. |
| Mixtral-8x7B-Instruct-v0.1.Q8_0.gguf | Partial backend runtime only | Bounded one-token backend MoE runtime evidence. | Later-generation divergence and continuation HTTP hang block readiness. |
| Qwen2.5-7B-Instruct-Q8_0.gguf | Planned exact-row candidate | Candidate selected. | No tokenizer, generation, API, WebUI, or support claim yet. |
| gemma-2-9b-it-Q8_0.gguf | Planned exact-row candidate | Candidate selected. | No tokenizer, generation, API, WebUI, or support claim yet. |
| Fortytwo-Network/Strand-Rust-Coder-14B-v1 | Planned Rust-coder validation target | Future validation target. | No load, tokenizer, GGUF, parity, API, WebUI, RSS, or throughput evidence claimed yet. |

## Non-Inheritance Rules

Support does not inherit across:

- model size
- model family
- Instruct/base/chat variant
- quantization format
- tokenizer lane
- chat-template shape
- context length
- API surface
- frontend readiness state
- nearby GGUF filename

## Promotion Checklist

Before a row moves into support language, it needs:

1. Exact source and GGUF identity.
2. Metadata and tokenizer/template proof.
3. Prompt-token parity.
4. Generation parity or explicit bounded runtime evidence.
5. API load/completion/chat behavior.
6. Frontend readiness behavior.
7. RSS/performance envelope where relevant.
8. Scrubbed artifact manifest and checksums.
9. Synchronized README, wiki, compatibility, status, API, and frontend wording.

The repository's [COMPATIBILITY.md](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md) remains the authoritative support ledger.
