# Keyboard Shortcuts and Desktop UX

Use this page when you need reliable desktop behavior with keyboard parity and pointer affordances.

## Core shortcut map

Built-in `SuperTreeView` keyboard actions:

- up/down: move selection (`selectPrevious()` / `selectNext()`)
- shift + up/down: extend range selection (`selectRange(...)`)
- home/end: jump to first/last visible node
- right/left: expand/traverse or collapse/parent behavior
- enter: primary action for focused node
- space: toggle expansion state

Common app-level shortcuts you should wire in host screens:

- `Ctrl+F` / `Cmd+F`: open search
- `Esc`: close search or clear focus state

## Desktop pointer affordances

Desktop expectations to preserve:

- hover feedback for rows,
- right-click row context menus,
- right-click background (root) context menu,
- visible selected row styling,
- predictable focus behavior after keyboard navigation.

Use:

- `contextMenuBuilder` for row actions,
- `rootContextMenuBuilder` for background actions,
- `TreeViewStyle.hoverColor` and `TreeViewStyle.selectedColor` for row states.

## Mobile parity guidance

Mobile does not have right-click, so use long-press equivalents.

Parity checklist:

- row actions are reachable with long-press,
- root actions are reachable from background long-press or overflow menu,
- no critical operation depends on hover-only visuals.

## Recommended `TreeViewConfig` baseline

```dart
const TreeViewConfig<FileSystemItem>(
  selectionMode: SelectionMode.multiple,
  expansionTrigger: ExpansionTrigger.tap,
  namingStrategy: TreeNamingStrategy.contextMenu,
  enableDragAndDrop: true,
)
```

Use `ExpansionTrigger.doubleTap` if your row tap should open details instead of expanding.

## Side-effect checks

Validate these together, not in isolation:

- keyboard navigation while search is active,
- keyboard selection after drag/drop reorder,
- search open/close shortcuts with focus restoration,
- context menus on both row and empty background,
- repeated key press handling (`Home`, `End`, arrows) at bounds.

## Technical Deep Dive

- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [Search and Filtering](Search-and-Filtering)
- [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
- [Testing and Quality](Testing-and-Quality)
