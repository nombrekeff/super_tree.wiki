# Super Tree Wiki

This wiki is the deep technical documentation for `super_tree`, a high-performance and highly customizable tree view package for Flutter.

If you are integrating this into a production app, read this wiki as a sequence:

1. Learn the mental model and API surface.
2. Pick interaction and search strategies.
3. Validate side effects (state, selection, persistence, empty/no-match/failure states).
4. Add tests for the behavior you depend on.

## Documentation Map

### Start Here

1. [Getting Started](Getting-Started)
2. [Core Concepts](Core-Concepts)
3. [API Reference](API-Reference)

### Core Architecture and State

- [Technical Guide](Technical-Guide)
- [TreeController Guide](TreeController-Guide)
- [State Persistence and Events](State-Persistence-and-Events)

### Search and Interaction

- [Search and Filtering](Search-and-Filtering)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [Async Lazy Loading](Async-Lazy-Loading)

### UI and Integration

- [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
- [Examples Cookbook](Examples-Cookbook)

### Quality and Operations

- [Testing and Quality](Testing-and-Quality)
- [Troubleshooting](Troubleshooting)

### Existing Example Walkthroughs

- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)

## Preview Gallery

### File System Explorer + Search

![File System Explorer with search active](images/file-system-search-macos.png)

### Todo List Tree

![Todo tree example preview](images/todo-tree-macos.png)

## Quick Task Routing

- I need first render fast: [Getting Started](Getting-Started)
- I need to understand data model and flattening behavior: [Core Concepts](Core-Concepts)
- I need method-level reference by concern: [API Reference](API-Reference)
- I need robust search behavior and highlight metadata: [Search and Filtering](Search-and-Filtering)
- I need desktop-grade interactions (shortcuts, multi-select, drag/drop): [Drag Drop and Selection](Drag-Drop-and-Selection)
- I need lazy loading with retries: [Async Lazy Loading](Async-Lazy-Loading)
- I need a ready-to-use file tree or todo tree UI: [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
- I need to persist expansion/selection state and react to mutations: [State Persistence and Events](State-Persistence-and-Events)
- I need a production-readiness checklist and test strategy: [Testing and Quality](Testing-and-Quality)
- I need known pitfalls and fixes: [Troubleshooting](Troubleshooting)

## Keep Docs and Media in Sync

Preview images are generated from the example app and committed to the repo.

- Canonical screenshots: `super_tree/assets/screenshots/`
- Wiki copies for embed stability: `super_tree.wiki/images/`

From the repo root:

```bash
scripts/capture_example_previews.sh
scripts/sync_preview_images_to_wiki.sh
```
