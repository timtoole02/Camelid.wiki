# Interfaces

> Camelid is one engine behind five front doors. This page covers what each one is for, how to start it, and where its boundaries are.

**Contents**

- [At a glance](#at-a-glance)
- [Desktop app](#desktop-app)
- [Browser chat](#browser-chat)
- [Code in Chat](#code-in-chat)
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
| **Code in Chat** | **Code** in the local web UI | Reviewed project edits, commands, checks, and Undo |
| **Agent mode** | `camelid chat --agent --model <gguf>` | Approval-gated tools in a repository |
| **Workspace** (preview) | **Workspace** in the web UI, or `camelid workspace ask` | Read-only analysis of a local folder |

These interfaces use the same Camelid engine and [[HTTP API|API Reference]]. Desktop launches the engine as a sidecar.

Other everyday commands:

| Command | Does |
|---|---|
| `camelid pull [model]` | Download a catalog GGUF into `./models` (or `--models-dir`); no argument lists the catalog |
| `camelid lan-key [--rotate]` | Create or show the LAN Chat credential ([[Remote Chat]]) |
| `camelid remote-chat start\|status\|stop` | Publish, inspect, or remove private Tailscale HTTPS access to Chat ([[Remote Chat]]) |
| `camelid verify <gguf>` | Replay a built-in reference-anchored request against one exact file; emits a sealed report |
| `camelid verify-receipt <receipt>` · `verify-receipts <dir>` | Re-verify one receipt, or audit the seal of every receipt under a directory |
| `camelid quantize <in> -o <out> [--type q8_0\|q4_0\|q4_k_m]` | Requantize a GGUF (default `q4_k_m`) |
| `camelid inspect <gguf>` · `inspect-source <path>` | Print GGUF metadata and tensor descriptors, or source readiness |
| `camelid tokenize --model <gguf> -p <text>` | Tokenize through the model's tokenizer (`llama-tokenize`-style JSON) |

`camelid --help` lists the rest, including benchmark and developer harnesses.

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

The chat surface includes live token counts, reasoning-token accounting for thinking-capable rows, an API-key field for authenticated servers, the **Inference Observatory** (driven by `/api/telemetry/stream`; its default view is the **Star Nursery** canvas, with Neural Field and Flow Bench behind a toggle), and image attachment on vision-capable rows.

Use `/api/capabilities` together with `/v1/health` to distinguish admission, loaded state, generation readiness, and support. Runnable rows may permit chat while retaining an amber numerical-variance warning. A route existing does not establish readiness or verified support.

See [[Chat Features]] for voice input, project context, the Knowledge Library, Memory, connected MCP tools, conversation files, and Changes. For another device, see [[Remote Chat]].

## Code in Chat

Choose **Code**, select a project folder, and describe the task. The server runs the Rust agent loop, shows real helper assignments, and pauses for file diffs and optional commands. Code requires an exact certified tool-capable artifact, a loopback engine, and local same-origin requests. [[Code in Chat]] covers approvals, checks, preview, follow-ups, and Undo.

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
| `--models-dir <dir>` | GGUF directory for picker availability and pulls (`CAMELID_MODELS_DIR`) |
| `--enable-thinking` | Render Qwen3/Gemma 4 thinking mode; opt-in, not parity-locked (`CAMELID_ENABLE_THINKING`) |

Switch models mid-session with `/models`.

## Agent mode

**Supported (experimental).** An approval-gated tool-calling loop, available interactively or headless:

```bash
camelid chat --agent --model models/Qwen3-4B-Q8_0.gguf
camelid agent exec "summarize the failing tests"      # headless
```

`agent exec` exits `0` answered, `1` failed, `3` inconclusive.

**What it does.** File tools jailed to `--workdir`, `run_shell` under the shell-sandbox policy, per-file checkpoints with `/diff` and `/undo`, session `/save` and `/resume` with model-identity re-validation, and transcript compaction when the context fills.

**Agent settings:**

| Flag | Default | Effect |
|---|---|---|
| `--workdir <dir>` | current directory | Sandbox root for file and shell tools |
| `--max-steps <n>` | `25` | Tool-call rounds per goal |
| `--shell-timeout <s>` | `30` | `run_shell` timeout in seconds |
| `--shell-sandbox <mode>` | `sandboxed` | `disabled` (no shell tool), `sandboxed` (seccomp + uid drop on Linux; fails closed where unenforceable), or `unrestricted` (cwd-pinned and timed only) |
| `--audit-webhook <url>` | unset | POST `agent.tool_call`/`agent.tool_result` events as JSON; async, drops on backpressure (`CAMELID_AUDIT_WEBHOOK`) |

**Opt-in capabilities**, all off by default:

| Flag | Grants |
|---|---|
| `--allow-net` | `web_search` and `http_fetch` |
| `--allow-fs` | File tools read/write outside `--workdir` (still approval-gated) |
| `--allow-mcp` | stdio MCP servers declared in `camelid.mcp.json` at the workspace root |
| `--trust-mcp-server <name>` | Trust and start that named server from `camelid.mcp.json` at startup; repeatable, requires `--allow-mcp` |
| `--auto-approve` | Run write/network tools without prompting; exec tools stay gated |
| `--today-is-a-good-day-to-die` (alias `--yolo`) | Auto-approve **everything**, including shell and subagents |

> [!WARNING]
> MCP tools are third-party code. Every one is approval-gated like a shell command, its output is treated as untrusted data, and the whole feature is refused under `CAMELID_PRODUCTION` — as is `--yolo`. Review every requested action before enabling additional tools or network access.

**Boundaries.** Agent mode requires a model marked `tool_capable` in the ledger, backed by a current `qa/agent-eval` PASS receipt — it refuses rows without one. The context envelope is the bounded 8192-token window the supported rows are validated to, and compaction targets it. macOS is the live-lane-evidenced host; Windows and Linux builds are CI-validated. Model quality beyond the receipted battery is not a claim — a 4B model remains a 4B model. Agent mode is a client-side loop over the already-validated serve lane and adds no token-level claim of its own.

Campaign record: [`DROVER_RECON.md`](https://github.com/timtoole02/Camelid/blob/main/docs/archive/campaigns/DROVER_RECON.md).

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

**Semantic retrieval.** When the exact Nomic embedding row is registered alongside an active tool-capable generation model, Workspace lazily builds a bounded, read-only, in-memory source-chunk index and injects top excerpts as explicitly untrusted memory. If embedding support is missing or fails, it degrades to the lexical/tool path. Workspace keeps no persistent vector index and makes no arbitrary-file indexing claim. (Chat's separate [Knowledge Library](Chat-Features#knowledge-library-and-collections) does persist its document index, in a local SQLite database.)

**Authentication.** Two independent local paths: browser requests keep the same-origin provenance check, and CLI requests present a process-rotated bearer capability. Both additionally require a loopback listener and a loopback `Host` — a bearer token never enables Workspace on a non-loopback bind. The token file is created only after startup completes, is mode `0600` on Unix, and is rotated on every successful server start. Override its path with `CAMELID_WORKSPACE_TOKEN_FILE`.

> [!NOTE]
> This design protects the loopback API from cross-site browser requests. It does not pretend to isolate mutually untrusted processes under the same OS account — a same-user process that can read your model files is already inside Camelid's local authority boundary.

Contract: [`docs/architecture/WORKSPACE_CLI.md`](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/WORKSPACE_CLI.md).

## Fabric: one address, several nodes

`camelid fabric serve` provides one address for request placement across independent nodes. It supports SSE streaming, separate client and node authentication, TLS on each hop, and a reloadable node list. Its default client listener is `127.0.0.1:8282`.

```bash
camelid fabric serve --node a=127.0.0.1:8181 --node b=127.0.0.1:8182
```

Remote node transport requires CA-pinned TLS or explicit cleartext acknowledgement. See [[Configuration & Deployment]] and the [Fabric guide](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md#fabric-proxy-policy) before connecting other machines. Companion commands include `fabric status`, `fabric route`, `fabric run`, and `fabric compare`.

Fabric places entire requests. The separate distributed Gemma lane splits one model's layers across hosts; see [[Architecture]].

---

Next: [[API Reference]] · [[Configuration & Deployment]] · [[Model Catalog]]
