# File System Explorer

## Related Topics

- [Home](Home)
- [Getting Started](Getting-Started)
- [Todo List Tree](Todo-List-Tree)
- [Technical Guide](Technical-Guide)

This example demonstrates a desktop-style explorer experience with search, sorting, context menus, and drag-and-drop.

## Preview

![File System Explorer with search active](images/file-system-search-macos.png)

## Run It

From the repository root:

```bash
cd example
flutter run -d macos
```

Open the `File System Explorer` tile in the example hub.

## Guided Walkthrough

### 1. Expand and scan the tree

- Expand folders and move around using pointer or keyboard focus.
- Notice that folders and files are rendered with different visuals and affordances.

### 2. Open search and filter quickly

- Open the search input from the example header controls/shortcuts.
- Type file-oriented queries such as `dart` or extension-style queries like `.dart`.
- Clear search to restore the full tree.

This behavior is powered by `TreeSearchController<T>` + `FuzzyTreeFilter`.

### 3. Try context actions

- Right-click a node to open contextual actions.
- Create file/folder, rename, and delete from the menu.
- Observe that node updates are reflected immediately in the tree.

### 4. Change visual preset and sorting

- Switch theme presets (for example VS Code-like vs Material-like).
- Change sorting mode and verify how siblings reorder.
- Confirm that interactions still feel consistent after changing view style.

### 5. Drag and drop nodes

- Drag a node over folders and between rows.
- Drop inside or between targets.
- Invalid moves are guarded to prevent inconsistent tree state.

## Useful Integration Pattern

```dart
final FuzzyTreeFilter<FileNodeData> filter = FuzzyTreeFilter<FileNodeData>(
	customMatchers: <TreeSearchMatcher<FileNodeData>>[
		FuzzyTreeFilter<FileNodeData>.extensionSuffixMatcher(
			extensionProvider: (TreeNode<FileNodeData> node) =>
					node.data.isDirectory ? null : node.data.extension,
		),
	],
);
```

Use this pattern when you want file-extension-aware matching without rewriting search logic per screen.

## Side-Effect Checklist For Your Own Explorer

- Empty query path: full tree restored cleanly.
- No-match path: user can clearly recover via visible clear action.
- Repeated actions: repeated rename, delete, and expand/collapse remain stable.
- Desktop parity: keyboard, right-click, hover, and focus states are all available.

## Related Topics

- [Home](Home)
- [Getting Started](Getting-Started)
- [Todo List Tree](Todo-List-Tree)
- [Technical Guide](Technical-Guide)
