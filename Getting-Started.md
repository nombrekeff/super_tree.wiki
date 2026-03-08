# Getting Started

This guide gets you to a reliable baseline quickly.

If you only keep one rule: use stable node IDs and own controller lifecycle in widget state.

## 1. Install

Add `super_tree` to your `pubspec.yaml`:

```yaml
dependencies:
  super_tree: ^0.2.0
```

Then run:

```bash
flutter pub get
```

## 2. Build Your First Tree

```dart
import 'package:flutter/material.dart';
import 'package:super_tree/super_tree.dart';

class FirstTree extends StatelessWidget {
  const FirstTree({super.key});

  @override
  Widget build(BuildContext context) {
    final List<TreeNode<String>> roots = <TreeNode<String>>[
      TreeNode<String>(
        id: 'documents',
        data: 'Documents',
        isExpanded: true,
        children: <TreeNode<String>>[
          TreeNode<String>(id: 'resume_pdf', data: 'Resume.pdf'),
          TreeNode<String>(id: 'budget_xlsx', data: 'Budget.xlsx'),
        ],
      ),
    ];

    return SuperTreeView<String>(
      roots: roots,
      prefixBuilder: (BuildContext context, TreeNode<String> node) {
        return Icon(node.hasChildren ? Icons.folder : Icons.insert_drive_file);
      },
      contentBuilder: (
        BuildContext context,
        TreeNode<String> node,
        Widget? renameField,
      ) {
        return renameField ?? Text(node.data);
      },
    );
  }
}
```

## 3. Understand the Minimal Builder Contract

`SuperTreeView` requires:

- `prefixBuilder`: left visual block (icon, checkbox, etc.).
- `contentBuilder`: main label/content area; honor `renameField` when non-null.

Recommended:

- `trailingBuilder`: optional row actions.
- `contextMenuBuilder`: right-click/long-press row actions.
- `rootContextMenuBuilder`: background actions for root-level operations.

## 4. Move to Controller-Backed State

Use `TreeController<T>` when you need runtime behavior.

```dart
final TreeController<String> controller = TreeController<String>(
  roots: roots,
  onNodeRenamed: (TreeNode<String> node, String newName) {
    debugPrint('Renamed ${node.id} to $newName');
  },
  onNodeDeleted: (TreeNode<String> node) {
    debugPrint('Deleted ${node.id}');
  },
);

controller.expandAll();
controller.setSelectedNodeId('resume_pdf');
```

Lifecycle rule:

- Create controller in `State.initState`.
- Dispose controller in `State.dispose`.
- Prefer one owning widget per controller instance.

## 5. Add Search in a Composable Way

```dart
final TreeSearchController<String> searchController = TreeSearchController<String>(
  treeController: controller,
  labelProvider: (String value) => value,
  expansionBehavior: TreeSearchExpansionBehavior.expandAncestors,
);

searchController.search('bud');
searchController.clearSearch();
```

Search behavior details: [Search and Filtering](Search-and-Filtering)

## 6. Add Validation Guardrails

Before release:

- Verify unique IDs for all nodes.
- Verify empty tree behavior.
- Verify no-match search behavior and clear recovery action.
- Verify repeated actions (expand/collapse, move, rename, delete, search open/close).
- Verify keyboard parity on desktop targets.
- Add tests for the behaviors your screen relies on.

Quality guidance: [Testing and Quality](Testing-and-Quality)

## 7. Choose Your Next Path

- Architecture and behavior model: [Core Concepts](Core-Concepts)
- Method-level references: [API Reference](API-Reference)
- Controller internals and mutations: [TreeController Guide](TreeController-Guide)
- Search strategy and match metadata: [Search and Filtering](Search-and-Filtering)
- Desktop interactions and drag/drop: [Drag Drop and Selection](Drag-Drop-and-Selection)
- Shortcut map and desktop/mobile parity: [Keyboard Shortcuts and Desktop UX](Keyboard-Shortcuts-and-Desktop-UX)
- Lazy loading and retries: [Async Lazy Loading](Async-Lazy-Loading)
- Sorting patterns and tradeoffs: [Sorting Strategy](Sorting-Strategy)
- Prebuilt UIs: [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
- Custom icons and visual consistency: [Icon Providers and Visual Customization](Icon-Providers-and-Visual-Customization)

## Technical Deep Dive

- [Home](Home)
- [Technical Guide](Technical-Guide)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
