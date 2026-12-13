# Fantarium Studio reference

Fantarium is the source example for the skill. Its exact gestures, tool names, limits and storage layout are project-specific. Read `AGENTS.md` and `STUDIO.md` in the Fantarium repository when working in this project.

| Workflow | Editor | MCP and API |
|---|---|---|
| Start working together | The project holds versioned AI guidance. The open Studio tab reports its view, active layer and selection. | `ai_context` reads guidance. `ai_meta` returns the context version, pending count and cursor. `collaboration_start` returns the draft session, revision, saved status, mode, cursor, up to ten open questions and the user briefing. The bridge composes the briefing from `/draft` and `/ai-comments`. |
| Create and triage | Middle-click captures the UI with a red marker. Use the map context menu for a world point, or the asset menu or properties for an asset. The Message Center filters tickets, shows unread activity and exposes open questions. | `ai_comments` lists brief or full threads from `/ai-comments`. Reuse the cursor with the same filters. For a cached inbox, refresh filtered snapshots after updates or use unfiltered deltas and filter locally. Filtered deltas can omit deleted threads and threads that no longer match. Use `needsAi` for snapshots. Bounded waits require explicit live mode and a cursor. |
| Reproduce | A ticket can retain a world position, asset or UI point and optional layer binding. Capture metadata survives screenshot expiry. | `ai_comment_context` returns capture-time context and, in full mode, available images. `ai_comment_attachment` retrieves a single attachment. UI and native captures expire one hour after capture. `restore_comment_view` moves the active Studio tab's camera for the current draft. After the tab reports the new view, use `inspect_view` with the returned view request ID. |
| Discuss and review | Thread replies, question markers, close/reopen, edit and delete are available. Autoclose is on by default for user-created comments. | `ai_comment_reply` sends reply, question or completion via `/ai-comments`. For `expectedCursor`, pass the thread's cursor. Completion becomes closed with Autoclose and resolved otherwise. `message_center_send` starts a general or anchored AI message. |
| Edit collaboratively | Browser and MCP share a draft. Saving persists it separately. The MCP panel shows the ten latest edits and opens the full history with compare, jump and clear actions. | `scene_query` returns reusable references. `selection` returns the browser selection and its token. `apply_edits` previews or applies an atomic batch via `/edits` and supports revision guards, scoped rebase and request receipts. `scene_check` checks the native view and movement. `mcp_history` and `undo_transaction` cover recorded edits and guarded undo. |

## Applying the collaboration rules

- Studio's saved comment context can include a UI surface ID (`anchor.surface`), capture time, draft session and revision, layer, camera, zoom and object hits. The draft revision identifies the map state. The [general metadata guide](message-metadata.md) describes separate fields for the application build and form schema when an application exposes them. For general messages, Fantarium's MCP tool accepts text, optional title and attachments, and an optional map or asset anchor.
- Treat a shared draft change and `save` as separate actions. Before a write, check the user's scope. Revision guards protect the draft from stale writes. This reference describes the local Studio workflow.
- Leave an unfinished handoff as a thread reply. Include the draft session, verified revision, transaction ID when available, remaining work and who acts next. On resume, reload the thread and check the draft and MCP history before applying a change again.
- The Message Center stores read markers in the browser. Ask for acknowledgment or review in the ticket discussion and record the user's reply against the relevant revision.

## Source locations

- Ticket storage and states in `tools/studio_comments.py`, UI capture and Message Center in `tools/editor/studio-comments.js`, and MCP tools in `tools/fantarium_mcp.py`.
- HTTP API and drafts in `tools/level_editor.py`, query and batch contracts in `tools/studio_queries.py`, merge rules in `tools/studio_transactions.py` and edit history in `tools/mcp_history.py`.
- API tests in `tests/studio_api.py` and browser tests in `tests/studio_playwright.js`.
