# Technical Guide

This page is the architecture-level overview. Use it to understand how the package behaves under state changes and why specific design choices exist.

For symbol-level API docs, use pub.dev:

- Package: https://pub.dev/packages/super_tree
- API docs: https://pub.dev/documentation/super_tree/latest/

## The Core Runtime Model

`super_tree` separates concerns into four layers:

1. Model layer: `TreeNode<T>` and optional domain payloads (`FileSystemItem`, `TodoItem`, custom models).
2. State layer: `TreeController<T>` manages expansion, selection, structural mutations, filtering, and lazy loading state.
3. Search orchestration layer: `TreeSearchController<T>` composes matching + expansion behavior during active query state.
4. View layer: `SuperTreeView<T>` renders visible nodes from a flattened list and wires desktop/mobile interactions.

This architecture keeps business behavior testable without a widget harness, while still enabling rich UI behavior in widgets.

## Why Flat Visible Lists Matter

Tree data is hierarchical, but rendering is list-based:

- The controller computes `flatVisibleNodes`.
- Expand/collapse mostly uses delta updates (insert/remove visible descendants) instead of full rebuilds.
- Fallback rebuild (`_rebuildFlatList`) is used when needed for correctness.

This gives predictable rendering costs tied to visible nodes rather than total tree size.

## State Domains and Their Side Effects

When you implement features, treat these as separate state domains:

- Structure state: add/remove/move nodes, parent references, root ordering.
- Visibility state: expansion, filter activation, search query.
- Selection state: single/multi/range selection and anchor node.
- Edit state: renaming node ID and temporary `isNew` nodes.
- Async state: lazy loading status (`idle/loading/error/loaded`) and retry behavior.
- Integrity state: non-fatal graph validation issues (`duplicateId`, `circularReference`).

A change in one domain often affects another. Example: active search changes visibility, which affects keyboard traversal and range selection behavior.

## Desktop-First Interaction Model

`SuperTreeView` ships with built-in keyboard intents/actions:

- Navigation: up/down/home/end.
- Expansion traversal: right/left.
- Primary action: enter.
- Toggle expansion: space.
- Range extension: shift + up/down.

This is important when building file-explorer style UIs and parity with desktop expectations.

## Search and Filter Pipeline

Search is not just text matching. It is a pipeline:

1. Query normalization and snapshot of expansion state.
2. Match computation over all nodes (`labelProvider` + matcher strategy).
3. Expansion behavior application (`expandAncestors`, `expandMatches`, etc.).
4. Filter application to the tree controller, including match index metadata.
5. Optional expansion restore on clear.

Details: [Search and Filtering](Search-and-Filtering)

## Integrity and Failure Model

The controller rejects invalid graph operations and keeps the tree alive:

- Duplicate IDs are rejected.
- Circular references are rejected.
- `lastIntegrityIssue` and per-node issue map provide diagnosable metadata.

This prevents silent corruption and gives the host app visibility into what was blocked.

Details: [TreeController Guide](TreeController-Guide), [Troubleshooting](Troubleshooting)

## Recommended Implementation Sequence

1. Build data model with stable IDs.
2. Render with `SuperTreeView` and a minimal builder set.
3. Introduce `TreeController` for runtime mutations.
4. Add search (`TreeSearchController` + `FuzzyTreeFilter`) only when needed.
5. Add lazy loading if full data is not available at startup.
6. Persist UI interaction state (`toJson/fromJson`) if users revisit the screen.
7. Add tests for high-risk flows (move, delete, search clear, lazy loading retry, no-match state).

## Deep-Dive Pages

- [Core Concepts](Core-Concepts)
- [API Reference](API-Reference)
- [TreeController Guide](TreeController-Guide)
- [Search and Filtering](Search-and-Filtering)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [Async Lazy Loading](Async-Lazy-Loading)
- [State Persistence and Events](State-Persistence-and-Events)
- [Testing and Quality](Testing-and-Quality)
