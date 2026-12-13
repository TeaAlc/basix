# Game editor collaboration

Use [Application integration](application-integration.md) for shared tickets, permissions, messaging, revision guards and tool contracts. This reference adds spatial context, views and runtime verification.

## Design editor feedback

- Use typed anchors for map points, assets, placed instances, groups, animation keys and UI surfaces as appropriate. Distinguish reusable definitions from instances. Keep the scene or layer scope and a safe last-known label and location so an unavailable target remains understandable.
- Extend [Message metadata](message-metadata.md) with scene and draft identity, editor build, active tool or mode, view ID, camera and projection, active and visible layers, viewport size, coordinate space and relevant hit IDs. A tile anchor may need grid and cell coordinates. A 3D anchor may need an instance ID, world or local space, camera transform and field of view. A playtest report may need the target build, runtime level or instance, input sequence, tick, seed or replay.
- Capture the UI before opening the composer or dismissing a menu. Mark the intended position in the transmitted image. A UI screenshot and a renderer image give different evidence. Offer keyboard access to capture and commenting alongside pointer gestures.
- Expose stable scene IDs and current view provenance. Distinguish an empty selection from an unavailable or stale view. If view restoration moves a user's camera, scope it to the correct editor client and describe that side effect. Guard selection edits with the revision and selection used to plan them.

## Work in the editor

- Identify the captured scene and current draft. Reproduce the view where supported. When restoration is asynchronous, wait for the intended editor client to confirm the new view and bind inspection to that view using its request or view ID where available. Confirm the current target by object ID, coordinate or hit test. Check whether the fix should affect an instance, a reusable definition or source data used to generate content. Inspect other uses before changing a shared definition.
- Preview a scoped change where possible. Apply through the editor and verify with the relevant viewport, renderer, simulation or target build. For a misplaced tile, compare the affected grid cell and visible layers. For a gameplay report, reproduce the input in the appropriate runtime and verify the outcome there. Record which view or runtime was checked.
- Keep draft changes, saving, publishing and rollback visible in the workflow. If a change is undone, check whether the completed ticket still describes the current map.

## Acceptance checks

- Submit a spatial comment and a screenshot comment with a menu open. Verify the marker, screenshot, structured metadata and navigation. Repeat with text only and after capture expiry.
- Switch views or tabs during inspection. Identify which scene revision and capture each result describes. Reject stale selection writes and undo the intended batch while preserving unrelated changes.
- For runtime reports, verify that the UI and tool responses distinguish authoring data from the runtime instance and the target build.
