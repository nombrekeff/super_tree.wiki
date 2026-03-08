# Drag Drop and Selection

This page explains selection semantics, keyboard behavior, and drag-and-drop mechanics.

## 1. Selection Modes

Configured via `TreeViewConfig.selectionMode`:

- `none`
- `single`
- `multiple`

Controller state is always authoritative:

- `selectedNodeIds`
- `selectedNodeId`
- anchor ID for range selection

## 2. Keyboard Selection and Navigation

Built-in `SuperTreeView` shortcuts include:

- Down/up: move selection
- Shift+down/up: extend range selection
- Home/end: jump to first/last visible node
- Right/left: expand/traverse or collapse/parent
- Enter: primary action (rename or toggle expansion)
- Space: toggle expansion

This behavior maps to desktop tree expectations.

## 3. Range Selection Semantics

`selectRange(targetId)`:

- Uses anchor node and visible list order.
- Selects contiguous range between anchor and target.
- Keeps original anchor for subsequent range extension.

If your filter or expansion state changes, visible ordering can change. Re-validate range behavior in those states.

## 4. Top-Level Selection for Bulk Moves

`getSelectedNodesInVisibleOrder(topLevelOnly: true)` excludes descendants of selected ancestors.

Why this matters:

- Bulk drag operations should not move both parent and child duplicates.

## 5. Drag-and-Drop Basics

Enable with `TreeViewConfig.enableDragAndDrop: true`.

Drop position types:

- `above`
- `inside`
- `below`

UI sensitivity settings:

- `dropEdgeBandFraction`
- `dropEdgeBandFractionForLeaf`
- `dropPositionHysteresisPx`

## 6. Drop Validation Hooks

`TreeViewConfig` supports:

- `canAcceptDrop(draggedNode, targetNode, position)`
- `canAcceptDropMany(draggedNodes, targetNode, position)`

Use these for domain rules (permissions, locked nodes, cross-root constraints).

## 7. Auto-Scroll While Dragging

Tune for large trees:

- `enableDragAutoScroll`
- `dragAutoScrollEdgeThresholdPx`
- `dragAutoScrollMaxStepPx`

Test on desktop and touch devices because pointer dynamics differ.

## 8. Safety and Integrity

Controller move operations enforce:

- No cycles
- No self-drop within same dragged selection
- Atomic restore if a multi-node move cannot complete

When move fails, inspect `lastIntegrityIssue`.

## 9. Side-Effect Checklist

Validate combinations:

- Multi-select + drag/drop
- Active search + drag/drop
- Sorted tree + drag/drop
- Context menu + selected set + delete
- Keyboard traversal after reorder

## Related Topics

- [TreeController Guide](TreeController-Guide)
- [State Persistence and Events](State-Persistence-and-Events)
- [Testing and Quality](Testing-and-Quality)
- [File System Explorer](File-System-Explorer)
