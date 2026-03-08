# Examples Cookbook

This page maps each example in `example/lib/examples/` to the feature it demonstrates and what to validate when adapting it.

## 1. File System Example

File: `example/lib/examples/file_system_example.dart`

Shows:

- full explorer UI shell
- theme switching
- sort modes
- search shortcuts
- context menus
- multi-select + drag/drop
- empty/no-selection/no-match detail panel states

Validate when adapting:

- no-match recovery
- delete/move behavior under multi-selection
- rename callback updates domain model

## 2. Todo List Example

File: `example/lib/examples/todo_list_example.dart`

Shows:

- todo-specific search keyword rules
- completion semantics
- drag-and-drop task ordering
- no-match detail panel state

Validate:

- repeated completion toggles
- query clear restoration
- task deletion during active search

## 3. Simple File System Example

File: `example/lib/examples/simple_file_system_example.dart`

Shows:

- minimal setup using `FileSystemSuperTree`
- default `TreeSort.foldersFirst`
- no custom search or context menu complexity

Use when:

- you need a fast baseline before adding advanced interactions

## 4. Async Lazy Loading Example

File: `example/lib/examples/async_lazy_loading_example.dart`

Shows:

- deferred children loading
- loading indicator customization
- one-time failure simulation and retry

Validate:

- repeated retry behavior
- node removal during in-flight loading

## 5. Integrity Guardrails Example

File: `example/lib/examples/integrity_guardrails_example.dart`

Shows:

- duplicate ID rejection
- circular reference rejection
- user-facing diagnostics via `lastIntegrityIssue`

Use when:

- you need to educate users/admins why an operation was blocked

## 6. Checkbox Example

File: `example/lib/examples/checkbox_example.dart`

Shows:

- custom row with checkbox state propagation
- tri-state visual approach in generic tree setup

Use when:

- your tree rows carry custom state outside prebuilt widgets

## 7. Complex Node UI Example

File: `example/lib/examples/complex_node_example.dart`

Shows:

- rich row rendering (status icon, priority chip, avatar)
- inline state mutation with custom visuals

Use when:

- you need card-like row UI beyond text + icon

## 8. Shared Search Utilities

Files:

- `example/lib/examples/shared/example_tree_search_logic.dart`
- `example/lib/examples/shared/example_tree_search_shortcuts.dart`
- `example/lib/examples/shared/example_tree_search_bar.dart`

Shows:

- reusable search open/close flow
- focus and text selection management
- shortcut wrappers (`Ctrl/Cmd+F`, `Esc`)

## Related Topics

- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
- [Search and Filtering](Search-and-Filtering)
- [Async Lazy Loading](Async-Lazy-Loading)
