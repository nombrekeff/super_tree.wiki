# Prebuilt Widgets and Themes

`super_tree` includes prebuilt widgets and theme presets to speed up common use cases.

## 1. FileSystemSuperTree

`FileSystemSuperTree` wraps `SuperTreeView<FileSystemItem>` with file-system-oriented defaults.

Inputs:

- `controller` or `roots`
- `style` and `logic`
- `fileSystemTheme` and/or `iconProvider`
- optional `prefixBuilder`, `contentBuilder`, `trailingBuilder`
- context menu builders

Default behavior:

- Prefix icons from icon provider
- Content labels with `TreeHighlightedLabel`
- Match-highlight integration through controller matched indices

## 2. TodoListSuperTree

`TodoListSuperTree` wraps `SuperTreeView<TodoItem>` with checkbox-first UX.

Default behavior:

- Tri-state checkbox for parent nodes
- Descendant propagation on toggle
- Ancestor sync after child toggles
- Completion-aware label styling (line-through)
- Optional `onTodoChanged` callback

Default sort:

- incomplete first, then title alphabetical

## 3. TreeViewStyle

Use `TreeViewStyle` to adjust visual behavior:

- `padding`
- `indentAmount`
- `idleColor`, `hoverColor`, `selectedColor`
- `dropIndicatorColor`
- `expandAnimationDuration`
- `textStyle`, `labelStyle`

## 4. TreeViewConfig<T>

Use `TreeViewConfig` for interaction behavior:

- `expansionTrigger`
- `enableDragAndDrop`
- `selectionMode`
- `namingStrategy`
- `defaultSortComparator`
- drop acceptance callbacks
- drag auto-scroll tuning
- `debugMode`

## 5. SuperTreeThemes Presets

Built-in presets:

- `SuperTreeThemes.vscode()`
- `SuperTreeThemes.material()`
- `SuperTreeThemes.compact()`

Each preset includes:

- `treeStyle`
- optional `fileSystemTheme`
- recommended host colors
- `toThemeData()` helper for container screen styling

## 6. Icon Providers

Available file-system icon providers:

- `MaterialFileSystemIconProvider`
- `CupertinoFileSystemIconProvider`

Use `prefixBuilderFromIconProvider(...)` for consistent icon mapping.

## 7. Recommended Pattern

1. Start with prebuilt widget defaults.
2. Override only one builder at a time.
3. Keep interaction behavior in `TreeViewConfig`.
4. Keep reusable visual language in style/theme objects.

## 8. Side-Effect Checks

When overriding builders:

- Preserve rename flow by rendering `renameField` when present.
- Preserve search highlight visibility when using custom text widgets.
- Preserve context menu affordances and hover selection feedback.

## Related Topics

- [API Reference](API-Reference)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
