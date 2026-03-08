# Todo List Tree

This example demonstrates hierarchical task management with checkboxes, search, and drag-and-drop.

## Preview

![Todo tree example preview](images/todo-tree-macos.png)

## What This Example Demonstrates

- Parent/child todo hierarchy and completion state rendering
- Search filtering with empty/no-result handling
- Drag-and-drop reordering and tree edits
- Side panel pattern for detail/empty states

## Run It

From the main repo root:

```bash
cd example
flutter run -d macos
```

Then open the `Todo List` tile.

## Capture/Recapture Preview

```bash
scripts/capture_example_previews.sh
scripts/sync_preview_images_to_wiki.sh
```

## TODO (Wiki Expansion)

- Add guided walkthrough for creating/editing/deleting todo nodes.
- Add keyboard flow notes for desktop users.
- Add advanced filtering examples (`done`, `open`, custom predicates).
