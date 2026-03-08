# State Persistence and Events

This page explains how to persist tree interaction state and react to structural changes.

## 1. What Persistence Covers

`TreeController.toJson()` stores interaction state:

- `expandedNodeIds`
- `selectedNodeIds`
- `anchorNodeId`
- schema `version`

It does not serialize business payload (`node.data`).

## 2. Restore Behavior

`fromJson(payload)` restores:

- expansion flags
- selected set
- anchor if still valid

Safety behavior:

- Unknown IDs are ignored.
- Missing keys are tolerated.
- Malformed values degrade gracefully.

## 3. Basic Persistence Pattern

Save on lifecycle events (route pop, app pause, periodic snapshots).

Restore after roots are available and indexed.

Pseudo-flow:

1. Build/resolve roots.
2. Construct controller.
3. Load persisted state payload.
4. Call `controller.fromJson(payload)`.

## 4. Event Stream vs Generic Listeners

Prefer `controller.events` when you only need structural mutations.

Event types:

- `TreeNodeAddedEvent`
- `TreeNodeRemovedEvent`
- `TreeNodeMovedEvent`
- `TreeNodeRenamedEvent`

Why:

- `addListener` fires for all state changes (selection, expansion, filtering, etc.).
- `events` lets you target persistence/workflows to meaningful mutations.

## 5. Common Event-Driven Workflows

- Persist content model after structural changes.
- Emit analytics for destructive operations.
- Trigger background synchronization only when data topology changed.

## 6. Side-Effect Checks for Persistence

Validate:

- Restoring with stale IDs after backend data changes.
- Restoring while active search is open.
- Restoring after sort comparator changes.
- Restoring after lazy-loaded nodes are still unloaded.

If restoring before lazy data is available, consider a second restore pass after children load.

## 7. Versioning Strategy

`toJson()` currently includes `version: 1`.

If you persist externally, keep your own wrapper envelope:

- storage key version
- feature flags
- timestamp

This helps migrate future payload shapes safely.

## Related Topics

- [TreeController Guide](TreeController-Guide)
- [Testing and Quality](Testing-and-Quality)
- [Troubleshooting](Troubleshooting)
