# Interfaces

> Camelid is one engine behind five front doors. This page covers what each one is for, how to start it, and where its boundaries are.

**Contents**
- [At a glance](#at-a-glance)
- [Desktop app](#desktop-app)
- [Browser chat](#browser-chat)
- [Terminal UI](#terminal-ui)
- [Agent mode](#agent-mode)
- [Workspace](#workspace)
- [Fabric: one address, several nodes](#fabric-one-address-several-nodes)

## At a glance

| Interface | Start it with | Best for |
|---|---|---|
| **Desktop app** | Install ([[Installation & Platforms]]) | Native app with a bundled engine and a Models page |
| **Browser chat** | `camelid serve --model <gguf>` | Everyday local chat |
| **Terminal UI** | `camelid chat` | Shell and SSH workflows |
| **HTTP API** | `camelid serve` | Integrating local inference into your own tools |
| **Agent mode** | `camelid chat --agent --model <gguf>` | Approval-gated tools in a repository |
| **Workspace** (preview) | **Workspace** in the web UI, or `camelid workspace ask` | Read-only analysis of a local folder |

All of them talk to the same engine and the same [[API Reference|HTTP API]]. Nothing is a separate runtime.

## Desktop app

A Tauri app that wraps the engine binary as a sidecar. It changes no engine behavior — the support contract, execution lanes, and API are identical to running `camelid serve` yourself.

What it adds over the CLI:

- A **Models** page that browses the catalog, checks whether a row fits the host, downloads with progress, and handles paired artifacts like the vision projector automatically.
- Model load/unload controls per card, and a default-model setting.
- Runtime settings — GPU toggle, memory analytics — that apply live.
- A models directory in Application Support that survives updates and reinstalls.

Windows and macOS only; see [[Installation & Platforms]] for install, signing, and upgrade details.

## Browser chat

```bash
camelid serve --model models/Llama-3.2-3B-Instruct-Q8_0.gguf
```

The React/Vite UI is compiled into the binary, so it is served from the same port as the API — no separate Node process. `serve` opens it automatically when run interactively; `--no-open` suppresses that.

The chat surface includes live token counts, reasoning-token accounting for thinking-capable rows, an API-key field for authenticated servers, the **Inference Observatory** (driven by `/api/telemetry/stream`), and image attachment on vision-capable rows.

Chat is enabled only when `/api/capabilities` reports exact-row support **and** `/v1/health` reports `loaded_now=true generation_ready=true`. A route existing is never enough to unlock it.

## Terminal UI

```bash
camelid chat
```

`chat` attaches to a `camelid serve` on `127.0.0.1:8181` — or spawns one if nothing is listening — opens a supported-model picker, and streams `/v1/chat/completions` live in a full-screen TUI.

| Flag | Effect |
|---|---|
| `--model <gguf>` | Load at startup instead of showing the picker |
| `--addr <host:port>` | Attach to (or spawn on) a different address |
| `--system <text>` | Initial system prompt |
| `--max-tokens <n>` | Tokens per turn (default 512) |
| `--temperature <f>` | 0 = greedy/deterministic (the default) |
| `--top-p`, `--top-k`, `--seed` | Sampling controls |
| `--no-stream` | Print the full response instead of streaming |
| `--plain` | Inline line REPL instead of the full-screen TUI |

Switch models mid-session with `/models`.

## Agent mode

**Supported (experimental).** An approval-gated tool-calling loop, available interactively or headless:

```bash
camelid chat --agent --model models/Qwen3-4B-Q8_0.gguf
camelid agent exec "summarize the failing tests"      # headless
```

`agent exec` exits `0` answered, `1` failed, `3` inconclusive.

**What it does.** File tools jailed to `--workdir`, `run_shell` under the shell-sandbox policy, per-file checkpoints with `/diff` and `/undo`, session `/save` and `/resume` with model-identity re-validation, and transcript compaction when the context fills.

**Opt-in capabilities**, all off by default:

| Flag | Grants |
|---|---|
| `--allow-net` | `web_search` and `http_fetch` |
| `--allow-fs` | File tools read/write outside `--workdir` (still approval-gated) |
| `--allow-mcp` | stdio MCP servers declared in `camelid.mcp.json` at the workspace root |
| `--auto-approve` | Run write/network tools without prompting; exec tools stay gated |
| `--today-is-a-good-day-to-die` (alias `--yolo`) | Auto-approve **everything**, including shell and subagents |

> [!WARNING]
> MCP tools are third-party code. Every one is approval-gated like a shell command, its output is treated as untrusted data, and the whole feature is refused under `CAMELID_PRODUCTION` — as is `--yolo`. Review every requested action before enabling additional tools or network access.

**Boundaries.** Agent mode requires a model marked `tool_capable` in the ledger, backed by a current `qa/agent-eval` PASS receipt — it refuses rows without one. The context envelope is the bounded 8192-token window the supported rows are validated to, and compaction targets it. macOS is the live-lane-evidenced host; Windows and Linux builds are CI-validated. Model quality beyond the receipted battery is not a claim — a 4B model remains a 4B model. Agent mode is a client-side loop over the already-validated serve lane and adds no token-level claim of its own.

Campaign record: [`DROVER_RECON.md`](https://github.com/timtoole02/Camelid/blob/main/DROVER_RECON.md).

## Workspace

A **read-only**, resumable analysis surface over a local folder — the **Workspace** tab in the web UI, or the CLI:

```bash
camelid workspace ask "what does the auth module do?"
camelid workspace threads
camelid workspace show <id>
camelid workspace compact <id> [--undo]
camelid workspace delete <id>
```

`ask --thread <id>` resumes a durable thread. Human mode writes the answer to stdout and progress to stderr; `--json` writes compact JSON, and streaming asks use JSON Lines. The CLI is a thin client over the same Workspace API the browser uses — it owns no separate agent loop, persistence format, or tool registry.

**Semantic retrieval.** When the exact Nomic embedding row is registered alongside an active tool-capable generation model, Workspace lazily builds a bounded, read-only, in-memory source-chunk index and injects top excerpts as explicitly untrusted memory. If embedding support is missing or fails, it degrades to the lexical/tool path. There is no persistent vector database and no arbitrary-file indexing claim.

**Authentication.** Two independent local paths: browser requests keep the same-origin provenance check, and CLI requests present a process-rotated bearer capability. Both additionally require a loopback listener and a loopback `Host` — a bearer token never enables Workspace on a non-loopback bind. The token file is created only after startup completes, is mode `0600` on Unix, and is rotated on every successful server start. Override its path with `CAMELID_WORKSPACE_TOKEN_FILE`.

> [!NOTE]
> This design protects the loopback API from cross-site browser requests. It does not pretend to isolate mutually untrusted processes under the same OS account — a same-user process that can read your model files is already inside Camelid's local authority boundary.

Contract: [`docs/architecture/WORKSPACE_CLI.md`](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/WORKSPACE_CLI.md).

## Fabric: one address, several nodes

`camelid fabric serve` puts a single HTTP address in front of several independent Camelid nodes, placing whole requests onto whichever node serves them:

```bash
camelid fabric serve --node a=host-a --node b=host-b --addr 127.0.0.1:8282
```

Defaults to `127.0.0.1:8282`. Companion commands: `fabric status`, `fabric route`, `fabric run`.

> [!WARNING]
> Two limits are deliberate. **The proxy has no key of its own and authenticates no client** — the `--allow-unauthenticated-remote` acknowledgement is the only way to bind it to a routable address, and it should only be used behind something that does authenticate. And `--bearer` (or `CAMELID_API_KEY`) is the token the proxy presents *to its nodes*: a node started with `--api-key` needs it, because `/v1/health` is exempt from that node's auth, so without a token the node looks ready and then answers every forwarded request with 401.

Request bodies are bounded at the same 16 MiB default a node uses. Streaming requests are refused with 400 rather than half-supported. Configuration: [[Configuration & Deployment]].

Fabric is request placement across independent nodes. It is not the same thing as the **two-Mac distributed lane**, which shards one model's layers across two hosts for memory headroom — see [[Architecture]].

---

Next: [[API Reference]] · [[Configuration & Deployment]] · [[Model Catalog]]
