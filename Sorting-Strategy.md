# Sorting Strategy

Use this page to choose and maintain stable ordering behavior across mutations, search, and persistence.

## Quick Start

```dart
final TreeController<FileSystemItem> controller = TreeController<FileSystemItem>(
  roots: roots,
  sortComparator: TreeSort.foldersFirst,
);
```

## Built-in sort options

`TreeSort` provides:

- `TreeSort.alphabetical`
- `TreeSort.reverseAlphabetical`
- `TreeSort.foldersFirst`
- `TreeSort.composite([...])`

## Compose your own strategy

```dart
final int Function(TreeNode<TodoItem>, TreeNode<TodoItem>) todoSort =
    TreeSort.composite<TodoItem>(
  <int Function(TreeNode<TodoItem>, TreeNode<TodoItem>)>[
    (TreeNode<TodoItem> a, TreeNode<TodoItem> b) {
      if (a.data.isCompleted && !b.data.isCompleted) {
        return 1;
      }
      if (!a.data.isCompleted && b.data.isCompleted) {
        return -1;
      }
      return 0;
    },
    (TreeNode<TodoItem> a, TreeNode<TodoItem> b) {
      return a.data.title.toLowerCase().compareTo(b.data.title.toLowerCase());
    },
  ],
);
```

## Where sorting is applied

Sorting is applied when:

- controller is created with `sortComparator`,
- `controller.sortComparator = ...` changes at runtime,
- structural mutations occur (`add`, `move`, etc.) with comparator active.

## Sort changes and refresh behavior

- Changing `controller.sortComparator` re-sorts and rebuilds visible rows.
- If you mutate `node.data` in place and sort keys changed, call `controller.refresh()`.

Example:

```dart
node.data.title = 'AAA Renamed';
controller.refresh();
```

## Side-effect checks

Validate these cases:

- active search + sort change,
- selection anchor behavior after reorder,
- drag/drop with active comparator,
- restore persisted selection where sorted order differs,
- repeated sort mode switching.

## Technical Deep Dive

- [API Reference](API-Reference)
- [TreeController Guide](TreeController-Guide)
- [Search and Filtering](Search-and-Filtering)
- [State Persistence and Events](State-Persistence-and-Events)
