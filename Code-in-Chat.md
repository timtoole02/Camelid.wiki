# Code in Chat

Choose **Code** beside **Chat** in the local web UI to work on a project folder. The Rust agent loop can read the project, propose edits, request commands, and report real helper activity. The [repository Code guide](https://github.com/timtoole02/Camelid/blob/main/docs/AGENTIC_CODING.md) is the detailed behavior and API contract.

## Start a session

1. Load an exact tool-capable model artifact with a recorded certified digest. A historical `tool_capable` label without the pinned digest is insufficient.
2. Choose **Code**, select the project folder, and add any project instructions or reference files. **Browse → New folder → Create & use** can create an empty project folder on the engine's machine.
3. Enable **Allow command requests** before starting if the task needs tests or builds. This permission is fixed for the session; each command still needs its own approval.
4. Describe the task. Read/search/plan tools run automatically. File changes pause for an exact diff; commands pause for the exact command and working folder.

Code requires a loopback engine and local same-origin requests. It is unavailable through the restricted LAN Chat surface. One coding run may be active per engine, and model transitions coordinate with read-only Workspace.

## Follow and steer the work

**Overview** shows the plan and activity. **Agents** shows assignments actually created by the lead, including each helper's files, findings, and recent actions. Helpers are read-only: they can read, list, and search, but cannot edit, execute commands, or delegate. Two may be active at once, with up to eight assignments across a run. They share the resident model; this is not a throughput claim.

Use **Send now** to correct the active task or **Send after task** to queue a follow-up. A correction takes effect at a model/tool boundary; a tool already admitted may finish. Pending proposals based on the older task are invalidated. Stop, failure, or restart leaves queued work visible for explicit continuation.

**Pause** waits before the next model request or action. **Stop** cancels generation and tools and joins helper threads; it does not undo completed edits. Switching views, reloading, or closing the browser leaves the server-owned run alive. A finished, stopped, failed, or interrupted session accepts a follow-up with its folder, model artifact, and permissions still bound to that session.

## Approvals and Undo

**Review file change** and **Review command** open exact details in the sidebar. File changes are applied independently, not as one atomic batch. A file must still match its saved original before application, and its applied contents before Undo; intervening user edits are preserved.

**Review edits → Auto-approve file changes** is off initially and applies only to this session's project. It can approve pending and future file edits, while retaining reviews, conflict checks, and Undo. Browser reloads retain the server choice; engine restarts reset it. It is unavailable under `CAMELID_PRODUCTION`. Commands always keep their own approval requirement.

File tools stay within the chosen folder and reject traversal, symlinks, `.git`, and `.camelid` destinations. An approved command runs with the current user's account permissions and is **not confined to that folder by an OS sandbox**. Commands are cancellable and limited to 120 seconds. File Undo does not reverse command side effects.

Task checkpoints group a turn's file reviews and restore them through journaled Undo after checking current versions. A later manual edit blocks restoration. An I/O failure during restoration can leave a partly restored group; completed Undo records remain available for a retry.

## Checks and preview

Under **Project**, configure the project's build or test command. **Checks** records the exact approved command, output, run identity, and changed-file fingerprints; later edits mark that evidence stale. The runtime allows bounded verification and repair attempts. A passing command proves only what that command checks.

Without a configured command, an existing `app.js` receives `node --check app.js`, which checks syntax only. The optional browser load check needs Node.js and an installed Chromium browser on the engine; it checks loading errors, not interactions. It is off by default and the built-in check currently supports Unix engines.

The documented static **Preview** inlines bounded local HTML/CSS/JavaScript resources inside an isolated frame. Opening a preview never creates a passing check. See the [current preview bounds and project settings](https://github.com/timtoole02/Camelid/blob/main/docs/AGENTIC_CODING.md#checks-preview-and-project-settings) before relying on it for a networked application.

After a passing check on the current file versions, explicitly save a reusable workflow to retain notes and verification settings for that project. Selecting it later supplies context; it grants no execution permission.

## Saved sessions and recovery

Sessions are stored under `coding-sessions` beside the Workspace memory database. `CAMELID_WORKSPACE_MEMORY_DB` relocates that database and the sibling coding/review stores. After an engine restart, a saved active run becomes **Interrupted**: observations remain, but saved approvals and commands are not replayed. Existing edits and their review history remain on disk.

Removing a finished session deletes its conversation/activity while retaining independent file-review and Undo history. Limits include 64 saved sessions, 100 turns per session, 8 MiB saved state, and a default 30-minute run budget. A stopped or failed outcome is not a success claim; **Turn finished** is not independent proof of correctness.

---

Next: [[Chat Features]] · [[Interfaces]] · [[API Reference]]
