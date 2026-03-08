# TreeController Guide

`TreeController<T>` is the behavior core of `super_tree`.

This page covers controller internals, operation semantics, and side effects you should validate.

## 1. Initialization and Indexing

At construction:

- Roots are accepted from `roots`.
- Duplicate IDs are rejected by `_canIndexNodes`.
- Accepted nodes are indexed recursively for O(1) lookup via `findNodeById`.
- Initial lazy state is normalized (`loaded` vs `idle`).
- Flat visible list is built.

Implication:

- If a root conflicts by ID, it is ignored, and integrity issue metadata is recorded.

## 2. Expansion and Visibility

Methods:

- `expandNode(node)`
- `collapseNode(node)`
- `toggleNodeExpansion(node)`
- `expandAll()` / `collapseAll()`

Behavior details:

- Expand/collapse uses delta updates to `flatVisibleNodes` when possible.
- `toggleNodeExpansion` will lazy-load first when applicable.
- If loading fails or returns empty, expansion is guarded.

Validate:

- Collapsing a parent hides descendants but does not erase their own expansion flags.

## 3. Selection Model

State:

- `_selectedNodeIds`
- `_anchorNodeId`

Methods:

- Single selection: `setSelectedNodeId`
- Toggle selection: `toggleSelection`
- Range selection: `selectRange`
- Keyboard helpers: `selectNext`, `selectPrevious`, `selectFirst`, `selectLast`
- Bulk readback: `getSelectedNodesInVisibleOrder(topLevelOnly: true)`

Important detail:

- Range selection is based on visible order in `flatVisibleNodes`.

## 4. Mutations

Methods:

- Add: `addRoot`, `addChild`
- Remove: `removeNode`
- Move: `moveNode`, `moveNodes`
- Rename/create: `renameNode`, `createNewRoot`, `createNewChild`

Mutation semantics:

- Duplicate IDs are rejected.
- Circular references are rejected.
- `moveNodes` is atomic for the requested set:
  - If one node is invalid, all are restored.
- Sorting is re-applied if a comparator is configured.

## 5. Filtering and Match Metadata

Methods:

- `applyFilter(...)`
- `clearFilter()`
- `getMatchedIndices(nodeId)`

Behavior:

- Filtering keeps ancestor/descendant context when collecting visible nodes.
- Match indices can be provided to drive highlighted label rendering.

## 6. Lazy Loading

Config:

- Pass `loadChildren` callback in controller constructor.
- Mark nodes with `canLoadChildren: true` when children are deferred.

State APIs:

- `getNodeAsyncState(...)`
- `isNodeLoading(...)`
- `hasNodeLoadError(...)`
- `clearNodeLoadError(...)`

Flow:

1. Set node to `loading`.
2. Await callback.
3. Validate loaded subtree IDs.
4. Attach children and mark `loaded`.
5. On error, mark `error` and capture `loadError`.

## 7. Integrity Diagnostics

Diagnostics:

- `lastIntegrityIssue`
- `integrityIssuesByNodeId`
- `getIntegrityIssueForNode(...)`
- `clearIntegrityIssues()`

Issue types:

- `duplicateId`
- `circularReference`

Use this to show non-fatal warnings in UI.

## 8. Persistence and Restore

Methods:

- `toJson()`
- `fromJson(...)`

What is persisted:

- Expanded IDs
- Selected IDs
- Anchor ID

What is not persisted:

- Business payload (`node.data`)
- Arbitrary custom model state

Unknown IDs in payload are ignored safely.

## 9. Event Stream

Use `controller.events` when you only care about structural changes.

Events:

- `TreeNodeAddedEvent`
- `TreeNodeRemovedEvent`
- `TreeNodeMovedEvent`
- `TreeNodeRenamedEvent`

This is often better than broad `addListener` callbacks for persistence triggers.

## 10. Side-Effect Validation Checklist

When adding or changing controller usage, verify:

- Mutation + selection interactions.
- Mutation + active search interactions.
- Mutation + sorting interactions.
- Move and delete under multi-selection.
- Lazy loading retry after failure.
- Persistence restore with stale or missing IDs.

## Related Topics

- [API Reference](API-Reference)
- [Search and Filtering](Search-and-Filtering)
- [State Persistence and Events](State-Persistence-and-Events)
- [Testing and Quality](Testing-and-Quality)
