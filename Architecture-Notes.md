# Architecture Notes

Camelid is a Rust-native local inference system built around an explicit support contract.

## High-Level Shape

```text
GGUF file
  -> metadata + tensor parsing
  -> tokenizer/template binding
  -> model configuration
  -> runtime execution plan
  -> generation engine
  -> OpenAI-compatible API
  -> WebUI readiness and chat surface
```

## Runtime Principles

- Keep supported rows exact and auditable.
- Preserve a safe default/reference path while optimized paths prove themselves.
- Keep Q8 execution parity-sensitive.
- Avoid dense materialization and memory spikes where lazy/file-backed execution can preserve correctness.
- Use typed unsupported states instead of silent best-effort behavior.
- Treat API and frontend readiness as product truth, not cosmetic state.

## Q8 Execution Direction

Q8_0 is currently the main correctness and performance lane. Important architectural direction:

- keep existing Q8 path as a reference/fallback
- use backend-owned packed runtime storage where evidence supports it
- keep default-off acceleration gates until parity and speed are proven
- separate Apple Silicon and Ubuntu x86 evidence
- do not use performance work to widen model support claims

## Frontend Contract

The WebUI should unlock chat only when:

1. the model is loaded
2. runtime generation is ready
3. the exact row is in the support contract
4. `/api/capabilities` agrees

## Architecture Docs

- [ARCHITECTURE.md](https://github.com/timtoole02/Camelid/blob/main/ARCHITECTURE.md)
- [DECISIONS.md](https://github.com/timtoole02/Camelid/blob/main/DECISIONS.md)
- [FORGELOCAL_INTEGRATION.md](https://github.com/timtoole02/Camelid/blob/main/FORGELOCAL_INTEGRATION.md)
- [Ubuntu x86 Q8 performance notes](https://github.com/timtoole02/Camelid/blob/main/docs/performance/ubuntu-x86-q8.md)
