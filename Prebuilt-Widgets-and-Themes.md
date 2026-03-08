# Prebuilt Widgets and Themes

Use this page when you want a strong default UI fast, then targeted customization.

## Quick Start

```dart
final SuperTreeThemePreset preset = SuperTreeThemes.vscode();

FileSystemSuperTree(
	controller: fileController,
	style: preset.treeStyle,
	fileSystemTheme: preset.fileSystemTheme,
	logic: const TreeViewConfig<FileSystemItem>(
		selectionMode: SelectionMode.multiple,
		enableDragAndDrop: true,
	),
)
```

## 1. `FileSystemSuperTree`

Use when your nodes are `FileSystemItem` and you want explorer-style defaults.

- Uses icon-provider-based prefixes.
- Uses `TreeHighlightedLabel` by default for search highlighting.
- Supports the same builder hooks as `SuperTreeView` when you need overrides.

Common inputs:

- Data: `controller` or `roots`
- Behavior: `logic`
- Visuals: `style`, `fileSystemTheme`, `iconProvider`
- Custom rendering: `prefixBuilder`, `contentBuilder`, `trailingBuilder`
- Menus: `contextMenuBuilder`, `rootContextMenuBuilder`

## 2. `TodoListSuperTree`

Use when your nodes are `TodoItem` and you want checkbox-first interactions.

- Tri-state parent checkbox behavior is built in.
- Child toggles recompute parent completion state.
- Default sort is incomplete-first, then title alphabetical.
- `onTodoChanged` lets you persist/sync external models.

## 3. `TreeViewStyle`

Use for visual language. Keep reusable style tokens here, not in row builders.

- Spacing: `padding`, `indentAmount`
- Row colors: `idleColor`, `hoverColor`, `selectedColor`
- Drag visuals: `dragAndDrop.indicatorColor`
- Text: `textStyle`, `labelStyle`
- Motion: `expandAnimationDuration`

## 4. `TreeViewConfig<T>`

Use for interaction semantics.

- Expansion: `expansionTrigger`
- Selection: `selectionMode`
- Renaming: `namingStrategy`
- Tap hooks: `onNodeTap`, `onNodeDoubleTap`
- Drag/drop: `enableDragAndDrop`, `dragAndDrop`
- Sorting default: `defaultSortComparator`
- Diagnostics: `debugMode`

## 5. Theme presets with `SuperTreeThemes`

Built-in presets:

- `SuperTreeThemes.vscode()`
- `SuperTreeThemes.material()`
- `SuperTreeThemes.compact()`

Each preset returns `SuperTreeThemePreset`:

- `treeStyle`
- optional `fileSystemTheme`
- host colors (`sidebarColor`, `surfaceColor`, etc.)
- `toThemeData()` helper for container screens

## 6. Icon providers

Use these for file-tree icon strategy:

- `MaterialFileSystemIconProvider`
- `CupertinoFileSystemIconProvider`
- Custom provider by implementing `SuperTreeIconProvider<T>`

Helper:

- `prefixBuilderFromIconProvider(...)` turns a provider into a `prefixBuilder`.

## 7. Side-effect checks

When overriding builders, verify:

- `renameField` is rendered when present.
- highlighted matches are still visible during search.
- right-click/long-press context menus still appear.
- keyboard selection and focus behavior still work.

## Technical Deep Dive

- [Icon Providers and Visual Customization](Icon-Providers-and-Visual-Customization)
- [Sorting Strategy](Sorting-Strategy)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [API Reference](API-Reference)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
