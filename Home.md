# Super Tree Wiki

Welcome. If you are new to `super_tree`, this wiki is built to help you get from first render to production-ready tree interactions without guesswork.

## Start Here

1. [Getting Started](Getting-Started): install, render your first tree, and understand the core building blocks.
2. [File System Explorer](File-System-Explorer): learn desktop-first interactions like search, context menus, and drag-and-drop.
3. [Todo List Tree](Todo-List-Tree): learn a practical product-style layout with filtering and empty states.
4. [Technical Guide](Technical-Guide): architecture notes and deeper API direction, with links to pub.dev docs.

## Common Tasks

- I want a minimal tree quickly: go to [Getting Started](Getting-Started).
- I want VS Code-like interactions: go to [File System Explorer](File-System-Explorer).
- I want search with domain keywords like `done` and `open`: go to [Todo List Tree](Todo-List-Tree).
- I want to understand controller/search architecture: go to [Technical Guide](Technical-Guide).

## Preview Gallery

### File System Explorer + Search

![File System Explorer with search active](images/file-system-search-macos.png)

### Todo List Tree

![Todo tree example preview](images/todo-tree-macos.png)

## What You Will Learn In This Wiki

- How `TreeNode<T>`, `TreeController<T>`, and `SuperTreeView<T>` fit together.
- How to wire reusable fuzzy search (`TreeSearchController<T>` + `FuzzyTreeFilter`).
- How to support desktop and mobile interaction patterns in one tree UI.
- How to keep behavior predictable through empty/no-match/repeated-action flows.

## Keep Docs And Media In Sync

Preview images are generated from the example app and committed to the repo.

- Canonical screenshots: `super_tree/assets/screenshots/`
- Wiki copies for embed stability: `super_tree.wiki/images/`

From the repo root:

```bash
scripts/capture_example_previews.sh
scripts/sync_preview_images_to_wiki.sh
```

## Related Topics

- [Getting Started](Getting-Started)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
- [Technical Guide](Technical-Guide)
