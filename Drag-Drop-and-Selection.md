# Drag Drop and Selection

Use this page to set up desktop-grade selection and drag/drop behavior safely.

## 1. Selection basics

Configured with `TreeViewConfig.selectionMode`:

- `SelectionMode.none`
- `SelectionMode.single`
- `SelectionMode.multiple`

Controller state is authoritative:

- `selectedNodeIds`
- `selectedNodeId`
- range anchor (used by `selectRange(...)`)

## 2. Keyboard behavior (desktop parity)

Built-in behavior includes:

- up/down: move selection
- shift + up/down: extend selection range
- home/end: jump to first/last visible node
- right/left: expand/traverse or collapse/parent
- enter: primary row action
- space: toggle expansion

For platform docs and shortcut references, see [Keyboard Shortcuts and Desktop UX](Keyboard-Shortcuts-and-Desktop-UX).

## 3. Range selection semantics

`selectRange(targetId)` uses visible order from `flatVisibleNodes`.

Implication:

- changing filter or expansion state changes visible order,
- range results can change,
- re-validate range-dependent actions after search/filter updates.

## 4. Multi-select bulk move safety

Use `getSelectedNodesInVisibleOrder(topLevelOnly: true)` before batch operations.

Why:

- avoids moving both a parent and its already-selected child,
- keeps batch moves predictable,
- matches desktop file-explorer behavior.

## 5. Drag/drop configuration

Enable drag/drop:

```dart
const TreeViewConfig<FileSystemItem>(
	selectionMode: SelectionMode.multiple,
	enableDragAndDrop: true,
)
```

Drop positions:

- `NodeDropPosition.above`
- `NodeDropPosition.inside`
- `NodeDropPosition.below`

Sensitivity controls in `TreeDragAndDropConfig`:

- `dropEdgeBandFraction`
- `dropEdgeBandFractionForLeaf`
- `dropPositionHysteresisPx`

## 6. Drop validation hooks

Use `TreeViewConfig.dragAndDrop` callbacks for domain rules:

- `canAcceptDrop(draggedNode, targetNode, position)`
- `canAcceptDropMany(draggedNodes, targetNode, position)`

```dart
final TreeViewConfig<FileSystemItem> logic = TreeViewConfig<FileSystemItem>(
	selectionMode: SelectionMode.multiple,
	enableDragAndDrop: true,
	dragAndDrop: TreeDragAndDropConfig<FileSystemItem>(
		canAcceptDrop: (
			TreeNode<FileSystemItem> dragged,
			TreeNode<FileSystemItem> target,
			NodeDropPosition position,
		) {
			if (position == NodeDropPosition.inside && !target.data.canHaveChildren) {
				return false;
			}
			return true;
		},
	),
);
```

## 7. Auto-scroll while dragging

Tune for large trees using `TreeDragAndDropConfig`:

- `enableAutoScroll`
- `autoScrollEdgeThresholdPx`
- `autoScrollMaxStepPx`

Validate on both desktop and touch screens.

## 8. Integrity and failure behavior

Controller move guards prevent invalid graph updates:

- cycle creation,
- self-drop collisions,
- partial batch failures.

On failures, inspect `lastIntegrityIssue` and `integrityIssuesByNodeId`.

## 9. Side-effect checklist

Validate:

- multi-select + drag/drop,
- active search + drag/drop,
- sorted trees + drag/drop,
- delete actions with mixed selected ancestors/children,
- keyboard traversal after reorder.

## Technical Deep Dive

- [Keyboard Shortcuts and Desktop UX](Keyboard-Shortcuts-and-Desktop-UX)
- [TreeController Guide](TreeController-Guide)
- [State Persistence and Events](State-Persistence-and-Events)
- [Testing and Quality](Testing-and-Quality)
- [Troubleshooting](Troubleshooting)
