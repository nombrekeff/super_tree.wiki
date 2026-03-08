# Getting Started

## Related Topics

- [Home](Home)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
- [Technical Guide](Technical-Guide)

## 1. Install

Add `super_tree` to your `pubspec.yaml`:

```yaml
dependencies:
  super_tree: ^0.1.0
```

Then run:

```bash
flutter pub get
```

## 2. Render Your First Tree

This is the smallest useful setup:

```dart
import 'package:flutter/material.dart';
import 'package:super_tree/super_tree.dart';

class FirstTree extends StatelessWidget {
  const FirstTree({super.key});

  @override
  Widget build(BuildContext context) {
    final List<TreeNode<String>> roots = <TreeNode<String>>[
      TreeNode(
        id: 'root',
        data: 'Documents',
        children: <TreeNode<String>>[
          TreeNode(id: 'resume', data: 'Resume.pdf'),
          TreeNode(id: 'budget', data: 'Budget.xlsx'),
        ],
      ),
    ];

    return SuperTreeView<String>(
      roots: roots,
      contentBuilder: (BuildContext context, TreeNode<String> node, Widget renameField) {
        return Text(node.data);
      },
    );
  }
}
```

## 3. Understand The Core Pieces

- `TreeNode<T>`: your hierarchical data model.
- `SuperTreeView<T>`: the renderer that displays visible rows efficiently.
- `TreeController<T>` (optional): use when you want runtime actions like create, rename, delete, expand/collapse, and selection control.
- `TreeSearchController<T>` (optional): use when you want search/filter behavior over an existing tree controller.

## 4. Add A Controller (When You Need Runtime Actions)

```dart
final TreeController<String> controller = TreeController<String>(
  roots: roots,
  onNodeRenamed: (TreeNode<String> node, String newName) {
    debugPrint('Renamed ${node.id} to $newName');
  },
);

controller.expandAll();
```

In real screens, keep controller lifecycle close to widget state so listeners and disposals stay predictable.

## 5. What To Build Next

- Want file explorer behavior (context menus, sorting, search, drag-and-drop): [File System Explorer](File-System-Explorer).
- Want task-focused UI with filtering and empty states: [Todo List Tree](Todo-List-Tree).
- Want architecture details and API direction: [Technical Guide](Technical-Guide).

## Common Pitfalls

- Reusing node IDs: each node ID should be unique in the tree.
- Skipping empty/no-match UX: search works best when users can clearly recover (for example, a visible "Clear Search" action).
- Mixing too much UI logic inline: move behaviors into controller callbacks for easier testing.

## Related Topics

- [Home](Home)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
- [Technical Guide](Technical-Guide)
