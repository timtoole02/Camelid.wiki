# API and WebUI

Camelid's product surface is designed to make local model readiness explicit. A model should not look chat-ready unless the backend runtime and support contract agree.

## API Surface

| Endpoint | Purpose |
| --- | --- |
| `/api/capabilities` | Reports runtime and exact-row compatibility/readiness. |
| `/api/models/load` | Loads a local model and returns readiness state. |
| `/v1/completions` | OpenAI-compatible completions endpoint for supported paths. |
| `/v1/chat/completions` | OpenAI-compatible chat-completions endpoint for supported paths. |

## Readiness Flow

1. A local GGUF path is loaded.
2. Camelid parses metadata and tokenizer/template shape.
3. Runtime readiness is computed.
4. Exact-row compatibility is checked.
5. `/api/capabilities` exposes the support contract.
6. The WebUI unlocks chat only when readiness and support agree.

## WebUI Principles

- Chat-first: the main surface should feel like a real local assistant, not an operator console.
- Fail-closed: unsupported models stay visibly unavailable instead of pretending to be ready.
- Exact-row aware: readiness follows the support matrix, not family-level guesses.
- Same product truth: backend, API, frontend, README, wiki, and compatibility docs should agree.

## Local Frontend

The frontend lives in [`frontend/`](https://github.com/timtoole02/Camelid/tree/main/frontend).

```bash
cd frontend
npm ci
npm run dev
```

By default, the UI talks to `http://127.0.0.1:8181`.

## Useful Docs

- [Frontend README](https://github.com/timtoole02/Camelid/blob/main/frontend/README.md)
- [Contributor quickstart](https://github.com/timtoole02/Camelid/blob/main/docs/CONTRIBUTOR_QUICKSTART.md)
- [Configuration](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md)
