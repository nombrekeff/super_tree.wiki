# Technical Guide

## Related Topics

- [Home](Home)
- [Getting Started](Getting-Started)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)

This guide is the practical bridge between quick-start usage and full API reference.
If you are looking for complete symbol-level documentation, use pub.dev as the source of truth.

## Architecture In Plain Terms

- `TreeNode<T>`: immutable-ish domain units that represent your hierarchy.
- `TreeController<T>`: state and mutation engine (selection, expansion, create/move/remove, rename).
- `SuperTreeView<T>`: efficient flat-list renderer over visible nodes.
- `TreeSearchController<T>`: query orchestration that applies filtering and expansion behavior.

The package keeps business logic in controllers so tree behavior is testable outside widget rendering.

## State And Side-Effects To Watch

When changing tree behavior, check both direct and indirect effects:

- State transitions: selection, expansion, rename mode, drag/drop ordering.
- UI surfaces: row rendering, highlights, empty states, no-match states.
- Interaction parity: keyboard, pointer, right-click/long-press.
- Repeated actions: toggling search repeatedly, repeated moves/expands, and retry flows.

## Search Stack

Use `TreeSearchController<T>` with a matcher strategy:

- `defaultTreeFuzzyMatcher`: good default for many cases.
- `FuzzyTreeFilter<T>`: reusable composition for keyword rules and custom matchers.
- `TreeSearchExpansionBehavior`: controls whether ancestors/matches auto-expand while searching.

For concrete examples, see the file-system and todo example pages.

## Recommended Workflow For Real Screens

1. Start with static `roots` and `SuperTreeView<T>`.
2. Introduce `TreeController<T>` once you need edits or external commands.
3. Add `TreeSearchController<T>` for search UX.
4. Verify empty/no-match/repeated-action paths before shipping.
5. Add widget and controller tests for high-risk interaction paths.

## Source References

- `example/lib/main.dart`
- `example/lib/examples/file_system_example.dart`
- `example/lib/examples/todo_list_example.dart`
- `test/controllers_test.dart`
- `test/widgets_test.dart`

## API Docs

- Pub package page: https://pub.dev/packages/super_tree
- API reference: https://pub.dev/documentation/super_tree/latest/

## Related Topics

- [Home](Home)
- [Getting Started](Getting-Started)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
