# Camelid Wiki

**Camelid is a Rust-native local inference backend for GGUF language models, built around evidence-backed support instead of optimistic compatibility claims.**

Camelid is not trying to say every local model probably works. It is building a local AI runtime that can say exactly what works, why it is trusted, and where the boundary stops. The server, OpenAI-compatible APIs, WebUI, validation artifacts, and public docs are expected to tell the same truth.

![Camelid WebUI chat surface](https://raw.githubusercontent.com/timtoole02/Camelid/main/docs/assets/camelid-readme-chat-surface-dark.png)

## Project Snapshot

As of **May 22, 2026**, Camelid has a real product surface and a deliberately narrow support contract.

| Area | Current state |
| --- | --- |
| Runtime | Rust GGUF loader and local generation runtime for supported rows. |
| API | OpenAI-compatible `/v1/completions` and `/v1/chat/completions`, plus Camelid model/readiness endpoints. |
| WebUI | React/Vite chat surface with fail-closed model readiness. |
| Support model | Exact-row only. No family-wide or neighboring-model inheritance. |
| Validation | Parity and smoke evidence is tracked against llama.cpp-backed reference behavior. |
| Performance | Active default-off Q8 acceleration work; no broad production-throughput claim yet. |

## What Is Supported Today

Read these as exact rows, not families:

| Exact row | Public status | Checked context boundary |
| --- | --- | --- |
| TinyLlama 1.1B Chat Q8_0 | Verified support | Bounded 512 context. |
| Llama 3.2 1B Instruct Q8_0 | Verified bounded support | 512 / 1024 / 2048 / 4096 / 8192 checked packs. |
| Llama 3.2 3B Instruct Q8_0 | Supported exact-row smoke | 512 / 1024 / 2048 checked packs. |
| Llama 3 8B Instruct Q8_0 | Verified bounded support | 512 / 1024 / 2048 checked packs. |

Active validation rows:

- `Mistral-7B-Instruct-v0.3.Q8_0.gguf` has strong validation evidence but is **not supported yet** until the contract is explicitly promoted across docs, API, and frontend.
- `Mixtral-8x7B-Instruct-v0.1.Q8_0.gguf` has bounded one-token backend MoE runtime evidence, but later-generation divergence and a continuation HTTP hang block support.

## Read First

- [[Current Status]] - the fastest operational read of where Camelid is now.
- [[Support Matrix]] - exact supported rows and what not to claim.
- [[Benchmark Highlights]] - performance wins, targets, and boundaries.
- [[API and WebUI]] - product surface, readiness flow, and endpoints.
- [[Validation and Evidence]] - how support moves from experiment to public truth.
- [[Roadmap]] - now, next, later.
- [[Contributor Guide]] - shortest safe path for local contributors.
- [[Architecture Notes]] - runtime shape and design principles.

## Core Product Rule

A row becomes supported only when all five surfaces agree:

1. Runtime behavior.
2. Artifact-backed validation.
3. API capability reporting.
4. Frontend readiness behavior.
5. Public documentation.

That is Camelid's trust contract: evidence first, broader claims later.

## Useful Links

- [Camelid repository](https://github.com/timtoole02/Camelid)
- [README](https://github.com/timtoole02/Camelid/blob/main/README.md)
- [Compatibility matrix](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md)
- [Status](https://github.com/timtoole02/Camelid/blob/main/STATUS.md)
- [Roadmap](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md)
- [Contributor quickstart](https://github.com/timtoole02/Camelid/blob/main/docs/CONTRIBUTOR_QUICKSTART.md)
