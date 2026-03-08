# Getting Started

## Install

```yaml
dependencies:
  super_tree: ^0.1.0
```

## Minimal Usage

```dart
import 'package:super_tree/super_tree.dart';

SuperTreeView<String>(
  roots: <TreeNode<String>>[
    TreeNode(
      id: 'root',
      data: 'Documents',
      children: <TreeNode<String>>[
        TreeNode(id: 'child1', data: 'Resume.pdf'),
        TreeNode(id: 'child2', data: 'Budget.xlsx'),
      ],
    ),
  ],
  contentBuilder: (context, node, renameField) => Text(node.data),
)
```

## Next

- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
- [Technical Guide](Technical-Guide)
