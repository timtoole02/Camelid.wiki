# Roadmap

Camelid's roadmap is not a feature wishlist. It is the sequence for widening support without weakening credibility.

## Now

Protect supported lanes and clear the next blocker.

- Preserve the TinyLlama Q8_0 gate.
- Preserve Llama 3.2 1B bounded 512/1024/2048/4096/8192 support.
- Preserve Llama 3.2 3B bounded 512/1024/2048 exact-row smoke support.
- Preserve Llama 3 8B bounded 512/1024/2048 support.
- Keep Mistral as active validation until explicit promotion is synchronized.
- Keep Mixtral fail-closed until later-generation divergence and continuation hang are fixed.
- Keep Ubuntu x86 Q8 acceleration default-off until route hit, parity, repeated same-host timing, and whole-model impact are proven.
- Keep README, wiki, compatibility, status, API, and frontend readiness copy aligned.

## Next

Promote only what can be defended row by row.

- Close Mistral 7B Instruct v0.3 Q8_0 as an exact-row support promotion, if the remaining contract work lands.
- Fix Mixtral blockers before any support wording.
- Widen Llama 3.2 3B only after broader prompt/template, memory/performance, API, and WebUI evidence all agree.
- Retain Q8 performance slices only when default-off, parity-preserving, measured, and meaningful at whole-model level.
- Broaden quantization support beyond Q8_0 with exact-row tests and docs.
- Expand tokenizer and chat-template coverage with fixtures and reference checks.

## Later

Broaden the product surface after correctness and release discipline are stable.

- Richer OpenAI API compatibility.
- Default-on performance optimization after correctness gates are stable.
- Packaging and portability across more platforms.
- Broader model-family expansion.
- Multi-model concurrency for local agent workloads.
- Exact-row Qwen, Gemma, and Rust-coder validation.

## Milestones

| Milestone | Status |
| --- | --- |
| TinyLlama 1.1B Chat Q8_0 supported gate | Complete. |
| Llama 3.2 1B Instruct Q8_0 bounded support | Complete inside checked bounds. |
| Llama 3.2 3B Instruct Q8_0 exact-row smoke | Complete inside checked bounds. |
| Llama 3 8B Instruct Q8_0 bounded support | Complete inside checked bounds. |
| Mistral 7B Instruct v0.3 Q8_0 exact-row validation | Active validation, not supported. |
| Mixtral 8x7B Instruct v0.1 Q8_0 runtime bring-up | Blocked partial runtime evidence. |
| Quantization breadth beyond Q8_0 | Planned. |
| Longer-context correctness | Planned. |
| API and sampling completeness | Planned. |
| Ubuntu x86 Q8 performance | Active default-off evidence work. |

For the plan of record, see [ROADMAP.md](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md).
