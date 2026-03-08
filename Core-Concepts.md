# Core Concepts

This page explains the mental model behind `super_tree` so API decisions are easier to reason about.

## 1. TreeNode<T> Is Your Domain Unit

`TreeNode<T>` stores:

- Identity: `id`
- Business payload: `data` (`T`)
- Structure: `children`, `parent`
- UI state: `isExpanded`, `isSelected`, `isNew`
- Async state: `canLoadChildren`, `nodeState`, `loadError`

Important behavior:

- Parent references are maintained when children are attached through controller internals.
- Duplicate sibling IDs are guarded in internal insert/add methods.
- `depth` is computed through parent traversal.

Guideline:

- Keep IDs stable and globally unique in your tree graph.

## 2. TreeController<T> Owns Tree Behavior

`TreeController<T>` is the state engine, not just a helper.

It manages:

- Expansion and flattening (`flatVisibleNodes`)
- Selection (single, toggle, range, anchor)
- Mutations (add, remove, move, rename)
- Filtering and match metadata
- Lazy loading and retry state
- Integrity issue reporting
- Event streaming (`events`)

Think of it as your tree domain service for UI behavior.

## 3. Flattened Visibility Model

Rendering is list-based.

- The controller computes `flatVisibleNodes`.
- Expand/collapse often uses delta updates.
- Full rebuild is used as a correctness fallback.

Why this matters:

- Efficient list rendering for large trees.
- Predictable keyboard traversal order.
- Simpler `ListView.builder` integration in `SuperTreeView`.

## 4. Search Is Separate from Tree Mutation

`TreeSearchController<T>` orchestrates query state and visibility.

It does not replace `TreeController<T>`; it drives it.

Search flow:

1. Snapshot expansion state when query starts.
2. Compute matches and matched indices.
3. Apply expansion behavior.
4. Apply filter to tree controller.
5. Clear search and optionally restore expansion snapshot.

## 5. Integrity Guardrails Are Non-Fatal

Invalid operations are rejected without crashing:

- Duplicate IDs
- Circular references

The controller records diagnostics:

- `lastIntegrityIssue`
- `integrityIssuesByNodeId`

This allows UI feedback while keeping the tree usable.

## 6. Interaction Is Cross-Platform but Desktop-Strong

`SuperTreeView` includes keyboard intents/actions for desktop expectations:

- Arrow navigation
- Home/end
- Expand/collapse traversal
- Range extension with shift+arrow
- Enter and space actions

It also supports pointer-first interactions like right-click context menus and drag-and-drop.

## 7. Prebuilt Widgets Are Opinionated Wrappers

- `FileSystemSuperTree` configures file/folder icon and label behavior.
- `TodoListSuperTree` configures checkbox + completion-aware rendering.

Use them for speed, then override builders where needed.

## 8. State Persistence Is Interaction-Focused

`toJson`/`fromJson` persist UI interaction state, not business payload:

- Expanded node IDs
- Selected node IDs
- Anchor node ID

This is useful for restoring user context when revisiting a screen.

## 9. Recommended Design Rules

- Keep business data in your model, behavior in controller, rendering in widgets.
- Treat search, selection, expansion, and mutation as separate state domains.
- Validate empty/no-match/failure/repeated-action paths early.
- Add tests for every behavior your product depends on.

## Related Topics

- [Technical Guide](Technical-Guide)
- [TreeController Guide](TreeController-Guide)
- [Search and Filtering](Search-and-Filtering)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [State Persistence and Events](State-Persistence-and-Events)
