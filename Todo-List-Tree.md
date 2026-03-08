# Todo List Tree

## Related Topics

- [Home](Home)
- [Getting Started](Getting-Started)
- [File System Explorer](File-System-Explorer)
- [Technical Guide](Technical-Guide)

This example shows a practical product-style todo workflow with hierarchy, completion state, search filtering, and a detail panel.

## Preview

![Todo tree example preview](images/todo-tree-macos.png)

## Run It

From the repository root:

```bash
cd example
flutter run -d macos
```

Open the `Todo List` tile.

## Guided Walkthrough

### 1. Explore parent/child task structure

- Expand task groups to inspect nested subtasks.
- Select different rows and watch detail context update.

### 2. Toggle completion state

- Mark a task complete and observe updated visuals.
- Verify parent/child structure remains intact after repeated toggles.

### 3. Search with domain keywords

- Search with regular terms (`plan`, `meeting`, and similar labels).
- Search with status keywords like `done`, `completed`, `open`, and `pending`.
- Clear search and confirm full tree visibility returns.

### 4. Handle empty/no-match state

- Enter a query that matches nothing.
- Confirm the no-result panel appears with a clear recovery action.
- Use "Clear Search" and confirm normal state restores correctly.

### 5. Reorder with drag-and-drop

- Drag rows to reorder tasks.
- Repeat moves to confirm tree behavior remains stable under multiple edits.

## Useful Filtering Pattern

```dart
final FuzzyTreeFilter<TodoItem> filter = FuzzyTreeFilter<TodoItem>(
	keywordRules: <TreeFilterKeywordRule<TodoItem>>[
		TreeFilterKeywordRule<TodoItem>(
			keywords: <String>{'done', 'completed'},
			predicate: (TreeNode<TodoItem> node) => node.data.isCompleted,
		),
		TreeFilterKeywordRule<TodoItem>(
			keywords: <String>{'open', 'pending'},
			predicate: (TreeNode<TodoItem> node) => !node.data.isCompleted,
		),
	],
);
```

This keeps filtering logic readable and testable as your todo model grows.

## Side-Effect Checklist For Your Own Todo Screen

- First-load state: useful default selection or clear empty detail guidance.
- No-selection state: detail panel remains informative, not blank/confusing.
- No-match state: visible recovery action (clear query).
- Repeated edits: repeated drag, toggle, and delete operations stay predictable.

## Related Topics

- [Home](Home)
- [Getting Started](Getting-Started)
- [File System Explorer](File-System-Explorer)
- [Technical Guide](Technical-Guide)
