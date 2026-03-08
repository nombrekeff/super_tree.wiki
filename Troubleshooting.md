# Troubleshooting

This page lists common integration issues and targeted fixes.

## 1. Node Does Not Appear After Add

Possible causes:

- parent is collapsed
- active filter excludes node
- duplicate ID caused add rejection

Checks:

- `parent.isExpanded`
- `controller.hasActiveFilter`
- `controller.lastIntegrityIssue`

## 2. Drag-and-Drop Seems Ignored

Possible causes:

- `enableDragAndDrop` disabled
- `canAcceptDrop` / `canAcceptDropMany` returns false
- attempted cyclic move blocked

Checks:

- `TreeViewConfig.enableDragAndDrop`
- validation callback logic
- `lastIntegrityIssue` for circular-reference details

## 3. Search Returns Nothing Unexpectedly

Possible causes:

- `labelProvider` is wrong
- `baseFilter` excludes intended nodes
- custom matcher too strict

Checks:

- print candidate labels from `labelProvider`
- temporarily remove `baseFilter`
- test with `defaultTreeFuzzyMatcher`

## 4. Search Clears but Tree State Looks Wrong

Possible causes:

- custom logic not calling `clearSearch()`
- `restoreExpansionOnClear` disabled

Checks:

- call `searchController.clearSearch()`
- verify `restoreExpansionOnClear` value

## 5. Lazy Node Never Loads

Possible causes:

- node not marked `canLoadChildren: true`
- no `loadChildren` callback provided
- callback throws silently

Checks:

- `controller.canNodeLoadChildren(node)`
- `controller.getNodeAsyncState(node.id)`
- `controller.getNodeLoadError(node.id)`

## 6. Rename UI Appears but Data Does Not Change

Possible causes:

- `onNodeRenamed` callback does not update your domain model
- custom `contentBuilder` ignores updated model fields

Checks:

- ensure callback mutates `node.data` or mapped model
- ensure builder reads current model values

## 7. Selection Looks Inconsistent After Mutations

Possible causes:

- selected IDs refer to removed nodes
- custom bulk actions do not re-check existence

Checks:

- verify node exists with `findNodeById(id)` before mutation
- call `deselectAll()` when appropriate after destructive actions

## 8. Persistence Restore Seems Partial

Possible causes:

- payload has stale IDs
- restore called before roots/index are initialized
- lazy-loaded branches are not loaded yet

Checks:

- call `fromJson` only after controller roots are initialized
- perform a second restore pass after lazy-loading if needed

## 9. Context Menu Not Showing

Possible causes:

- `contextMenuBuilder` returns empty list
- right-click/long-press target not on row surface

Checks:

- return at least one `ContextMenuItem`
- verify interaction surface and gesture handling in custom row widgets

## 10. Performance Feels Slow on Large Trees

Possible causes:

- expensive widgets in `contentBuilder`
- frequent full rebuild triggers outside controller flow

Checks:

- profile custom row builders
- cache expensive formatting where possible
- avoid unnecessary setState bursts in parent screen

## Related Topics

- [Core Concepts](Core-Concepts)
- [TreeController Guide](TreeController-Guide)
- [Async Lazy Loading](Async-Lazy-Loading)
- [Testing and Quality](Testing-and-Quality)
