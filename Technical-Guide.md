# Technical Guide

This page is an index for deeper technical material.

## Core Concepts

- `TreeNode<T>` is the domain model for each tree item.
- `TreeController<T>` manages expansion, selection, and structural mutations.
- `SuperTreeView<T>` renders visible rows efficiently via a flat-list approach.
- `TreeSearchController<T>` adds query-driven filtering and expansion behavior.

## API Docs

- Pub package page: https://pub.dev/packages/super_tree
- Generated API docs: follow repository release docs process.

## Example Source

- `example/lib/main.dart`
- `example/lib/examples/file_system_example.dart`
- `example/lib/examples/todo_list_example.dart`

## TODO (Wiki Expansion)

- Add architecture diagrams and state flow examples.
- Add migration notes as public API evolves.
