# Chat Features

The desktop app and embedded browser UI share Chat. These workflows complement model generation; each keeps its own storage, permission, and compatibility boundaries.

## Voice input

Press the microphone beside Send, speak, and choose **Stop and transcribe**. Camelid inserts an editable English transcript while preserving your draft. Review it and press Send yourself. Recordings are limited to 30 seconds; Cancel discards the recording.

On first use, choose **Download speech model** for the approximately 154 MB, hash-pinned `whisper-tiny.en` model. Later transcription works offline through the Rust CPU speech pipeline. Recordings go only to the configured Camelid server and are not saved by this feature. A remote server processes the recording remotely.

Microphone access needs localhost or HTTPS; plain HTTP over a LAN is insufficient. Install the speech model through the host's full interface before using transcription on restricted LAN Chat. This is English dictation, not streaming captions or spoken assistant replies. See [voice setup and API](https://github.com/timtoole02/Camelid/blob/main/docs/voice-input.md).

## Projects and conversation context

Open **Projects → New project** to save instructions and reference files, then choose **New chat** from its card. **Conversation context** above the composer can attach an existing chat to a project, control inheritance, and add conversation-specific instructions or files. **Save context** applies changes; **Cancel** leaves saved context unchanged.

**Included in the next request** shows what will be sent. Reference files are static UTF-8 copies treated as data; re-add a file to refresh it. PDF/DOCX extraction uses separate attachment controls. Selected context stays through chat compaction, but adherence still depends on the model.

Each project or conversation supports eight files of up to 32 KiB each and a combined 96 KiB context limit. Context is saved on the device, is sent to the chosen endpoint, and is excluded from transcript exports. Removing a project leaves its chats intact. This feature adds no engine filesystem authority or cross-device synchronization. See [context and storage details](https://github.com/timtoole02/Camelid/blob/main/docs/PROJECT_CONTEXT.md).

## Conversation files and downloads

Completed code blocks, structured replies, and embedded MCP outputs offer **Preview** and **Download**. Open **Files** to browse outputs from the whole conversation, switch between Preview and Source, or change a download filename. Renaming an output does not rename a workspace file.

Chat's HTML/SVG previews disable scripts, network requests, forms, and nested frames. JSON is formatted; CSV previews are bounded to 100 rows and 40 columns while downloads retain the full data. Incomplete streaming code blocks cannot yet be previewed or downloaded. See [output previews](https://github.com/timtoole02/Camelid/blob/main/docs/OUTPUTS_AND_CHANGES.md).

## Review a local file change

Choose **Review file change** on completed text output, or **Changes → New review**. Select a workspace and relative destination, then **Prepare review**. This saves the original and proposed complete file contents without modifying the destination.

Inspect the diff, Before, and After views, then **Approve & apply** or **Reject**. Application refuses if the file changed since preparation. **Undo this change** restores the original, or removes a newly created file, only if the applied contents still match. There is no force-undo option.

Changes supports bounded UTF-8 files and rejects traversal, symlinks, Git metadata, and Camelid state directories. It does not execute commands. Reviews survive restarts, but deleting a review removes its Undo snapshot. Changes requires a loopback engine and is unavailable through restricted LAN Chat; previews and downloads remain available there. [[Code in Chat]] adds a coding-session workflow on top of these reviews.

## Connected tools (MCP preview)

1. Open **Connections → Add server**. Configure an installed local executable and JSON argument array, or a remote HTTPS Streamable HTTP endpoint (localhost may use HTTP).
2. Save, then **Connect**. Inspect discovered tools in **Details → Available tools**. Connecting a local server starts its program under your user account.
3. Load an exact tool-capable model. In Chat's **Tools** picker, select individual tools or a server group; optionally save a named tool set for reuse.
4. Send the prompt. Each proposed call shows its server, tool, and exact arguments. Choose **Allow once**, **Deny**, or **Stop**. Results or denials return to the model automatically.

Connections are not sandboxes. Store remote bearer credentials in named environment variables, not URLs or arguments. Saving configuration does not connect a server, and saved connections restart disconnected. Applying a saved tool set does not connect its servers or grant approval.

Connected calls retain per-call approval and cannot promise Undo for external effects. A timeout does not prove that a remote action did not run. This preview supports up to 16 selected tools and eight tool rounds per send. Structured output must be off for connected-tool use. OAuth, legacy HTTP+SSE, and MCP resource/prompt interfaces are outside this initial tools-only surface.

Connections require a loopback engine and same-origin requests; they are unavailable on restricted LAN Chat and are separate from read-only Workspace. See [MCP configuration, limits, and API](https://github.com/timtoole02/Camelid/blob/main/docs/MCP.md).

---

Next: [[Code in Chat]] · [[Remote Chat]] · [[Model Catalog]]
