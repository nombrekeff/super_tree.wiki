# Todo List Tree

This example demonstrates a task-oriented tree with:

- Hierarchical todo data
- Parent-child checkbox sync behavior
- Search with keyword semantics (`done`, `open`, etc.)
- Drag-and-drop reordering
- Clear no-match recovery UI

## Preview

![Todo tree example preview](images/todo-tree-macos.png)

## Run It

From the repository root:

```bash
cd example
flutter run -d macos
```

Open the `Todo List` tile.

## Key Building Blocks

From `example/lib/examples/todo_list_example.dart`:

- `TreeController<TodoItem>` for structure + selection.
- `TodoListSuperTree` for checkbox-first rendering.
- `TreeSearchController<TodoItem>` with:
	- `labelProvider: (item) => item.title`
	- `expansionBehavior: expandAncestors`
	- `FuzzyTreeFilter<TodoItem>` keyword rules.

## Search Semantics in This Example

Keyword rules are mapped to task status:

- `done`, `completed` => `node.data.isCompleted == true`
- `open`, `pending` => `node.data.isCompleted == false`

This allows both natural-language and status-based filtering.

## Behavior Walkthrough

### 1. Parent-child checkbox logic

- Toggle a parent node:
	- Descendants are updated recursively.
- Toggle leaf nodes:
	- Ancestors are recomputed.
- Tri-state visuals are used when descendants are mixed.

### 2. Search and restore

- Open search using toolbar icon or `Ctrl/Cmd+F`.
- Type both text labels and status keywords.
- Clear search and verify expansion/visibility restoration.

### 3. Reordering

- Drag and reorder sibling and nested tasks.
- Repeat moves to verify no instability after multiple operations.

### 4. Detail and empty states

- When query returns no visible tasks, the detail pane shows no-result guidance.
- Clear action should always be visible and recover the full list.

## Side-Effect Checklist for Todo Integrations

- Completion state side effects:
	- Descendants update correctly.
	- Ancestors recompute correctly.
- Search side effects:
	- No stale query state after closing search.
	- No stale highlight metadata after clear.
- Mutation side effects:
	- Delete does not break selection or focus assumptions.
	- Reorder preserves node identity and parent references.
- UX side effects:
	- No-selection state remains informative.
	- No-match state has an immediate recovery action.

## Technical Deep Dive

- [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
- [Search and Filtering](Search-and-Filtering)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [Keyboard Shortcuts and Desktop UX](Keyboard-Shortcuts-and-Desktop-UX)
- [Sorting Strategy](Sorting-Strategy)
- [Testing and Quality](Testing-and-Quality)
- [Troubleshooting](Troubleshooting)
