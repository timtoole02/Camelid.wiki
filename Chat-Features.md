# Chat Features

The desktop app and embedded browser UI share Chat. These workflows complement model generation; each keeps its own storage, permission, and compatibility boundaries.

## Voice input

Press the microphone beside Send, speak, and choose **Stop and transcribe**. Camelid inserts an editable English transcript while preserving your draft. Review it and press Send yourself. Recordings are limited to 30 seconds; Cancel discards the recording.

On first use, choose **Download speech model** for the approximately 154 MB, hash-pinned `whisper-tiny.en` model. Later transcription works offline through the Rust CPU speech pipeline. Recordings go only to the configured Camelid server and are not saved by this feature. A remote server processes the recording remotely.

Microphone access needs localhost or HTTPS; plain HTTP over a LAN is insufficient. Install the speech model through the host's full interface before using transcription on restricted LAN Chat. This is English dictation, not streaming captions or spoken assistant replies. See [voice setup and API](https://github.com/timtoole02/Camelid/blob/main/docs/voice-input.md).

## Projects and conversation context

Open **Projects → New project** to save instructions and reference files, then choose **New chat** from its card. **Conversation context** above the composer can attach an existing chat to a project, control inheritance, and add conversation-specific instructions or files. **Save context** applies changes; **Cancel** leaves saved context unchanged.

**Included in the next request** shows what will be sent. Reference files are static UTF-8 copies treated as data; re-add a file to refresh it. PDF/DOCX extraction uses separate attachment controls. Selected context stays through chat compaction, but adherence still depends on the model.

Each project or conversation supports eight files of up to 32 KiB each and a combined 96 KiB limit for its instructions and files; instructions are capped at 12,000 characters, and up to 24 projects can be saved. Context is saved on the device, is sent to the chosen endpoint, and is excluded from transcript exports. Removing a project leaves its chats intact. This feature adds no engine filesystem authority or cross-device synchronization. See [context and storage details](https://github.com/timtoole02/Camelid/blob/main/docs/PROJECT_CONTEXT.md).

## Knowledge Library and collections

Attach documents from the composer's **Attach** menu. **Attach → Collections** opens the **Knowledge library** window, which holds everything you have uploaded. The library reads PDF, Word (`.docx`), HTML, plain text, Markdown, CSV, JSON, and common source-code files, up to 64 MB per file. **Watched folders** keep the library in step with a local folder (only from the local UI on a loopback engine).

- **Collections.** From the library, create, rename, and delete named sets of documents, or upload straight into one. A document can sit in any number of collections; removing it from one, or deleting the collection, leaves it in the library.
- **Projects and chats.** A project searches the collections chosen in its editor, and its chats inherit them unless turned off under **Conversation context** or by removing the composer chip. A chat or project searches at most 16 collections.
- **Whole library.** **Attach → Whole library** searches every indexed document and uses only passages close in meaning to the message. It needs search by meaning.
- **Citations.** Results reach the model as quoted source excerpts. Each citation in the reply is clickable and verifiable against the original file's bytes.

Search is keyword-only by default; when the exact `nomic-embed-text-v1.5.Q8_0.gguf` embedding model is in the models directory, it becomes hybrid keyword-plus-meaning search, and the composer shows indexing progress. The library is stored on the engine host in a persistent SQLite database ([[storage and switches|Configuration & Deployment]]); restricted LAN Chat neither offers nor searches it. See [project context and collections](https://github.com/timtoole02/Camelid/blob/main/docs/PROJECT_CONTEXT.md#knowledge-collections) and [embeddings](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/EMBEDDINGS.md#knowledge-library-integration).

## Memory

Memory is **off by default**. Turn it on in **Settings → Memory** or on the **Memory** page. After a reply, the model may offer up to three facts about you from your message as **Remember this?** — nothing is kept until you choose **Remember** (or **Edit** it first). You can also add memories yourself on the Memory page, where each one shows where it came from.

Memories in use are sent with every chat message as one labelled **Memory** context source, after instructions and before reference files — at most 50 facts and 6,000 characters per request. **Use memory in this chat** under **Conversation context** turns it off for one chat. Memory applies to Chat only, not Code.

Memories live in the UI's storage on this device (desktop storage or the browser's, per address) — there is no server API, and another browser or device has its own memory. Exports exclude them; **Forget everything** clears them. See [`docs/MEMORY.md`](https://github.com/timtoole02/Camelid/blob/main/docs/MEMORY.md).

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
