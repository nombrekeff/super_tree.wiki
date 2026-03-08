# Icon Providers and Visual Customization

Use this page when you want custom prefix icons and consistent visual styling.

## 1. Start with built-in providers

For file-system trees:

- `MaterialFileSystemIconProvider`
- `CupertinoFileSystemIconProvider`

You can pass provider overrides through:

- `FileSystemTreeTheme(iconProvider: ...)`, or
- `FileSystemSuperTree(iconProvider: ...)`.

## 2. Build custom icon logic

For custom data models, implement `SuperTreeIconProvider<T>`.

```dart
class PermissionIconProvider extends SuperTreeIconProvider<PermissionNode> {
  @override
  Widget getIcon(TreeNode<PermissionNode> node) {
    if (node.data.isGroup) {
      return const Icon(Icons.folder, size: 18);
    }
    if (node.data.isAllowed) {
      return const Icon(Icons.check_circle, size: 18);
    }
    return const Icon(Icons.block, size: 18);
  }
}
```

Use the helper to keep prefix rendering clean:

```dart
final Widget Function(BuildContext, TreeNode<PermissionNode>) prefixBuilder =
    prefixBuilderFromIconProvider<PermissionNode>(
  iconProvider: PermissionIconProvider(),
);
```

## 3. Keep styling in style/theme objects

Use:

- `TreeViewStyle` for reusable row visuals,
- `SuperTreeThemePreset` for bundle-style app-level presets,
- `FileSystemTreeTheme` for file-tree-specific label/icon tokens.

Avoid scattering visual constants across row builders.

## 4. Safe override pattern

When overriding `contentBuilder` or `prefixBuilder`:

- keep `renameField` rendering intact,
- keep search highlights visible (`TreeHighlightedLabel` or equivalent),
- keep icon contrast readable in both selected and hovered states.

## 5. Side-effect checks

Validate:

- icon updates after expand/collapse changes,
- highlight visibility under custom text widgets,
- hover and selected states with your chosen icon colors,
- context menu target affordance (icon-only rows should still feel clickable).

## Technical Deep Dive

- [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
- [API Reference](API-Reference)
- [File System Explorer](File-System-Explorer)
- [Testing and Quality](Testing-and-Quality)
