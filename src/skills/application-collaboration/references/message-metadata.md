# Message metadata

Capture enough structured context when a message is created for another person or agent to find the original situation. Capture the context for text-only messages and replies when it is relevant. General messages can have an audience and no record or view anchor. Automated messages can reference a job or event instead of a screen.

## Choose fields by purpose

| Purpose | Fields to consider |
|---|---|
| Identify the message | Stable message ID assigned by the owning application, thread or conversation ID if threaded, creation timestamp with time zone, verified sender or system producer where available, and audience or visibility inherited from the channel or explicitly selected. Where offline submission is supported, keep a stable local or operation ID and link it to any ID returned on acceptance. |
| Locate the application surface | Application ID, application release or build, stable screen or form ID, and where useful a field, component or action ID, form schema version, view mode or workflow step. For background work, use the operation, job or event type and its ID. Prefer stable identifiers to translated labels or full URLs. |
| Locate the affected work | Workspace, project or tenant scope as applicable, affected system, typed record reference, stable record ID and any relevant subrecord or selected item. Keep the environment if the application has separate production, staging or test systems. |
| Explain the observed state | Observation timestamp, record revision or ETag when available, and the relevant observed state or step. Keep application release, form schema version, record version and workflow state distinct. Record unknown values as unknown. |
| Help reproduce the result | Include only relevant detail such as an error code, approved correlation ID, locale, integration run ID, or a sanitized excerpt or capture. A screenshot is optional evidence with its own lifetime. |

An invoice report can give the invoice ID, form and field IDs, observed version and validation error code without storing the bank account field value. A game editor comment may need a scene ID, editor build, scene revision and layer. A general team update may need only the message envelope and audience.

Choose platform details by what helps reproduce the report.

| Case | Useful additional context |
|---|---|
| Web layout report | Browser engine or version and viewport size, alongside the screen ID. |
| Desktop report involving multiple windows | The relevant window or view reference and document ID, with OS version if behavior depends on it. |
| Smartphone report after rotation or resume | Orientation or app lifecycle state, with OS version if relevant. |

## Capture, expose and retain

1. **Capture where the message originates.** Snapshot the relevant context before opening the composer or navigating away. Record when it was observed separately from message creation and, when observable, acceptance by the destination. If the selection or record changes while the draft is open, preserve the original observation. Show the reference the message will use and let the sender explicitly choose a new target. For API and system messages, collect the context from the originating request, job or event.
2. **Keep provenance and history.** Derive sender, scope and permissions from trusted local or authenticated application state as applicable. Validate supplied references and distinguish application-verified, client-observed and user-supplied fields when that affects trust. Keep the observation distinct from later target links and live status. If the sender corrects or relinks a submitted message, preserve an edit record where retention rules permit. The original observation may require redaction or deletion.
3. **Store and serve the smallest useful snapshot.** Use typed, allowlisted fields with a schema version when structured context is supported. Preserve available context for older messages and support records with no metadata. Keep it separate from attachment bytes. Brief inbox results can expose safe labels and indicators. Authorized detail views can return the snapshot and resolve the current record separately. Apply access and visibility checks to both the message and the referenced resource, including lists, exports and notifications. Filter sensitive identifiers or values where access differs.
4. **Limit what is collected.** Avoid copying entire forms, raw URLs with parameters, tokens, cookies, unrestricted logs, hidden fields or personal data unrelated to the report. Scrub or omit sensitive values before capture or transmission. Define retention for metadata and visual evidence separately. If a target is missing or inaccessible, retain only the context the requester may still see and report that the target cannot be opened.

## Verify the flow

- Create a text-only report from a form. Move to another record while the composer is open, then send it. Confirm the original form ID, app build, record version and observation time remain available and distinct from the current state.
- Create a general message without an anchor and a system message without a screen. Both should work. Verify old messages remain readable and screenshot expiration removes only the evidence scheduled to expire.
- Open a thread from another role or tenant. Confirm private context stays protected even in inbox previews, notifications and links. Confirm that edited links and new observations are distinguishable from the original capture.
