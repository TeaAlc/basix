# Business workflows

## Design a process people and agents can operate

1. Map one real case with the process owner. Identify its trigger, business goal, roles, records, current tools and the system authoritative for each outcome. Include the common exception and who can resolve it.
2. Describe each important transition using its starting state, allowed actor, preconditions, intended effect and observable result. Identify the states for waiting, rejection, cancellation and uncertain outcomes where relevant. Keep operational state separate from ticket, message and review state.
3. Add approval where the process requires it. Record who may decide, precisely what scope or version they approve, and which subsequent changes invalidate the decision. For workflows spanning systems, identify the point at which a local action creates an external commitment and its evidence.
4. Design recovery and handoff alongside the normal path. Report the last confirmed step, external reference, uncertainty, remaining work and next owner. For an already effective external action, define cancellation, amendment or another business correction as its own transition with its own authority.

## Work a case

Identify the correct record and environment. Get its current state from the system of record. Check who is authorized for the next transition and whether its preconditions still hold. When state is uncertain after a timeout, use the authoritative system, job status or integration reference to reconcile the outcome before attempting another external action. A response that confirms submission supports reporting submission. Report the downstream result when it is confirmed.

| Case | Expected handling |
|---|---|
| Purchase request changes after approval | Compare the new quantity or total with the approved scope and apply the process's approval rule before placing the order. |
| ERP times out while sending an order | Use the order or operation reference to check delivery status before reissuing. Route unresolved cases to the responsible operator and preserve the original reference. |
| Invoice form reports a validation error | Record form and field IDs, application build, invoice reference, observed record version and error code where available. Reproduce in the right environment using only the values needed for diagnosis. |
| User asks for an order status | Read the authoritative status and give its source and observation time where relevant. Use the existing case if further action is requested. |

Test the normal path alongside stale approval, duplicate events, partial completion and failed downstream confirmation. Match logs and retention to the process and keep personal information restricted to the people and systems that need it.
