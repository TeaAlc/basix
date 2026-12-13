# Application integration

Use only the capabilities the workflow needs. Decide per record and action which component owns the state. In a standalone app this can be the document model or local store, using the application's rules and applicable OS permissions. For shared remote state, the owning service authorizes and confirms writes. A single app may use both models.

## Messages, tickets and coordination

- Give work items and discussions stable IDs. Support general messages and feedback anchored to records, fields or views where useful. For message creation and access, use [Message metadata](message-metadata.md). If a tracker owns the ticket, link to it and define which system owns each state.
- Keep the message audience visible to the sender. Distinguish delivery, unread and read, requested and received acknowledgments, the current responder, and an authorized review decision. Request acknowledgment or review in the discussion and associate the response with the version or scope it addresses. Offer close and reopen where applicable. When approval is required, record the reviewer, decision and approved version or scope before closing. Auto-close is a workflow setting.
- Keep discussion, the state of the underlying work and the edit or audit history distinct. A handoff can be a structured entry or a thread reply. Record the work item, environment, draft or session ID when applicable, verified version, prior action receipts, remaining work and next owner or responder. Use a thread revision guard for concurrent updates where available.

## Handoff to a ticket tracker

| Situation | Workflow |
|---|---|
| A user asks the agent to move a tile through an editor feedback thread. | Use Application Collaboration. Check the captured and current draft, verify the edit, and update the editor thread within scope. |
| A user asks the agent to reopen a support case. | Use [Basix Ticket Management](../../basix-ticket-management/SKILL.md). Confirm the transition in the ticketing service. |
| An editor thread exposes a reproducible defect and the user asks the agent to file it with the issue tracker. | Use both skills. Use the thread to recover the build, record version, and reproduction context. Create or reconcile the issue through the ticket workflow and link the confirmed issue to the thread if authorized. |

When handing off to a tracker, establish the target instance and project, and check for an existing case that covers the issue before creating a new one. Transfer only the evidence the destination audience may access and needs to act. Use stable references and safe links where permitted. Keep each system's identity and state authoritative for its own record. A linked issue can be open after an app thread closes, and confirmation that a case was filed does not confirm the requested fix or approval. When an outcome is uncertain, reconcile it in the system that owns that action before trying again.

## Shared operations and tools

| Capability | Contract |
|---|---|
| Session briefing | Identify the current application context, work scope, unresolved questions and available feedback paths. Use the current project guidance and, where applicable, identify the active draft, revision and save status. Offer a compact briefing and fetch further detail on demand. Keep optional live updates bounded and stoppable. |
| Permissions | Check each action and resource where the operation is enforced, consistently across supported interfaces. Separate viewing, commenting, making changes, approval and external execution. Derive identity, delegation and scope from the trusted local or authenticated context as applicable. A denied action leaves protected state intact. |
| Queries and sync | Offer compact lists, filters and pagination, with thread details and individual attachments by ID. Reuse a cursor only with the same query or feed. If filtered updates can omit removals or items that no longer match, refresh the filtered snapshot or consume an authorized unfiltered feed and filter locally. |
| Preview and change | Resolve affected IDs and the current version. When supported, preview the expected changes, then apply with a revision or a selection guard. Reject conflicting edits and preserve independent ones when safe. Prefer one atomic write for a local batch when the application can guarantee it. |
| Execution and recovery | Bind safe retries to an operation ID and payload. Return a result or receipt identifying the affected record and what the result confirms. When effects cross system boundaries, track confirmed and uncertain outcomes per step. Check authoritative status before reissuing an uncertain action. Use guarded undo for reversible local changes or a distinct authorized corrective action for effects already made outside the app. |
| Inspection | Verify in the application, authoritative API, runtime or target system as appropriate. Return brief results by default. Fetch diagnostics or comparison evidence explicitly when needed. |
| MCP or other transport | Reuse the operations of the application component that owns the action. Document tool prerequisites, scope, side effects, result semantics and recovery options. |

## Offline work and reconnect

- When queued submission is supported, persist the local draft or queued action across restarts with a stable operation ID, original context, target and applicable account or workspace. Distinguish locally saved, queued, accepted by the owning system and delivered to the audience where observable. A local save can itself be final for a local-only action.
- On reconnect, check the current identity and scope, and revalidate the target version where the action depends on it. Keep conflicts, rejected actions and uncertain outcomes visible. Reuse the same operation ID for safe retries and reconcile uncertain external effects before sending another request. A queued action must stay associated with its intended account or workspace when the user switches accounts.

## Acceptance checks

- If the app has a Message Center for collaboration tickets, verify that it appears in the default upper-right location when opened and that any separate button to open it is in the same corner.
- Read a record and create a message with an authorized role. Verify that disallowed edits, reviews or external actions are rejected through each interface.
- Introduce a conflicting edit after preview, interrupt after a write and then resume. Verify that new work is preserved and a replay does not repeat the prior effect.
- Request review from one of several recipients. Verify that reading or acknowledging leaves review pending. Record an authorized decision against the scope actually reviewed.
- Test cursor reconnect across multiple pages, including removed or reclassified items. Test ambiguous external status separately from known failure.
- If offline submission is supported, create a message offline, close and reopen the app, then reconnect. Verify that the queued state and original capture survive and that retrying yields one visible message. Test that a conflicting revision is visible and switching accounts preserves the original destination.
