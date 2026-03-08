# Testing and Quality

This page defines a practical quality baseline for `super_tree` integrations.

## 1. Why Testing Matters Here

Tree UIs have many interacting state domains:

- expansion
- selection
- search/filter
- rename/edit mode
- drag/drop
- async load state

Most regressions happen at domain boundaries, not in isolated happy paths.

## 2. Existing Test Coverage in This Repo

Core files:

- `test/controllers_test.dart`
- `test/widgets_test.dart`

Current coverage includes:

- DFS flattening and expansion behavior
- sorting
- ancestry and cycle checks
- move-node and move-nodes integrity
- filtering behavior
- search behavior
- drag/drop mechanics
- keyboard interactions
- context menus
- auto-scroll drag behavior

## 3. Required Validation Categories

For feature work, validate:

- Happy path:
  - action works once.
- Failure path:
  - invalid move, duplicate ID, async error.
- Empty state:
  - no selection, empty tree, no search results.
- Repeated actions:
  - repeated search open/close, repeated drag/drop, repeated rename/delete.
- Restore state:
  - persistence payload restore with stale IDs.

## 4. Recommended Test Split

Controller tests (fast, deterministic):

- mutation correctness
- filtering semantics
- persistence payload behavior
- integrity diagnostics

Widget tests:

- keyboard shortcuts and focus behavior
- context menu interactions
- drag-drop hit zones and drop outcomes
- search panel visibility and recovery actions

## 5. High-Risk Regression Scenarios

Add tests for these whenever touched:

- move while selection contains ancestor and descendant
- clear search after multiple query changes
- rename during active search
- delete selected nodes while detail panel is open
- lazy loading error then retry success

## 6. Example Commands

From repository root:

```bash
flutter test
```

Specific files:

```bash
flutter test test/controllers_test.dart
flutter test test/widgets_test.dart
```

## 7. Production-Readiness Checklist

Before release:

- no integrity warnings in normal flows
- no orphaned selection after deletes/moves
- no stuck loading/error nodes after retries
- no inaccessible actions for keyboard-only users on desktop
- no dead-end no-match state without clear recovery

## Related Topics

- [TreeController Guide](TreeController-Guide)
- [Search and Filtering](Search-and-Filtering)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [Async Lazy Loading](Async-Lazy-Loading)
- [Troubleshooting](Troubleshooting)
