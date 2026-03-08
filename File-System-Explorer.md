# File System Explorer

This example demonstrates a VS Code-style tree workflow with:

- Search (`Ctrl/Cmd+F`, `Esc`)
- Context menus on nodes and root surface
- Drag-and-drop with multi-selection
- Theme presets and sort modes
- Empty/no-selection/no-match right-panel states

## Preview

![File System Explorer with search active](images/file-system-search-macos.png)

## Run It

From the repository root:

```bash
cd example
flutter run -d macos
```

Open the `File System Explorer` tile.

## What This Example Actually Uses

From `example/lib/examples/file_system_example.dart`:

- `TreeController<FileSystemItem>` with `onNodeRenamed` and `onNodeDeleted` callbacks.
- `TreeSearchController<FileSystemItem>` with:
	- `labelProvider: (item) => item.name`
	- `expansionBehavior: expandMatchesAndAncestors`
	- `FuzzyTreeFilter.extensionSuffixMatcher` for extension queries like `.dart`.
- `FileSystemSuperTree` for file/folder-focused defaults.
- `TreeViewConfig` with:
	- `enableDragAndDrop: true`
	- `selectionMode: SelectionMode.multiple`
	- `namingStrategy: TreeNamingStrategy.contextMenu`

## Workflow Walkthrough

### 1. Navigation and selection

- Select one row and inspect details in the right panel.
- Multi-select rows and verify bulk-selection detail state.
- Deselect everything and verify the empty-detail hint state.

### 2. Search behavior

- Open search with toolbar icon or `Ctrl/Cmd+F`.
- Query examples:
	- `tree`
	- `read`
	- `.dart`
- Verify:
	- Matched rows remain visible with ancestor context.
	- No-match state shows a clear recovery action.
	- `Esc` closes search and restores previous expansion state.

### 3. Context operations

- On folder node: create file/folder, rename, delete.
- On file node: rename, delete.
- On tree background: create root file/folder, expand all, collapse all.

### 4. Sorting and themes

- Sort modes: none, alphabetical, folders-first.
- Theme presets: VS Code, Material, compact.
- Validate behavior consistency after style and sort changes.

### 5. Drag-and-drop

- Move selected items above, below, or inside folder targets.
- Validate cycle guards and invalid move rejection.
- Repeat drag operations to confirm state consistency.

## Side-Effect Checklist for Explorer Integrations

- Search side effects:
	- Expansion restore after clear.
	- No stale highlighted indices after query reset.
- Selection side effects:
	- Bulk actions handle missing nodes safely.
	- Detail panel handles zero/one/many selections.
- Mutation side effects:
	- Rename updates underlying model data.
	- Delete and move operations keep index integrity.
- Interaction parity:
	- Mouse, keyboard, right-click/long-press all functional.

## Recommended Extensions

- Persist controller state (`toJson/fromJson`) when reopening the screen.
- Listen to `controller.events` and persist only structural changes.
- Add lazy loading for large remote directories.

## Technical Deep Dive

- [Search and Filtering](Search-and-Filtering)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [Keyboard Shortcuts and Desktop UX](Keyboard-Shortcuts-and-Desktop-UX)
- [State Persistence and Events](State-Persistence-and-Events)
- [Async Lazy Loading](Async-Lazy-Loading)
- [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
- [Sorting Strategy](Sorting-Strategy)
- [Icon Providers and Visual Customization](Icon-Providers-and-Visual-Customization)
