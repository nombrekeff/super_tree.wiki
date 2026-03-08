# Super Tree Wiki

Practical guides for `super_tree`, from first render to robust behavior.

Suggested reading order:

1. Build a basic tree.
2. Add selection, search, and drag/drop.
3. Validate side effects (state, persistence, empty/no-match/failure paths).
4. Add tests for the behaviors your screen depends on.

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
- [Keyboard Shortcuts and Desktop UX](Keyboard-Shortcuts-and-Desktop-UX)
- [Async Lazy Loading](Async-Lazy-Loading)

### UI and Integration

- [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
- [Icon Providers and Visual Customization](Icon-Providers-and-Visual-Customization)
- [Sorting Strategy](Sorting-Strategy)
- [Examples Cookbook](Examples-Cookbook)

### Quality and Operations

- [Testing and Quality](Testing-and-Quality)
- [Troubleshooting](Troubleshooting)

### Existing Example Walkthroughs

- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)

## Preview Gallery

<table>
	<tr>
		<td align="center"><strong>File System Explorer + Search</strong><br><img src="images/file-system-search-macos.png" alt="File System Explorer with search active" width="360" /></td>
		<td align="center"><strong>Todo List Tree</strong><br><img src="images/todo-tree-macos.png" alt="Todo tree example preview" width="360" /></td>
	</tr>
</table>

## Quick Task Routing

- I need first render fast: [Getting Started](Getting-Started)
- I need to understand data model and flattening behavior: [Core Concepts](Core-Concepts)
- I need method-level reference by concern: [API Reference](API-Reference)
- I need robust search behavior and highlight metadata: [Search and Filtering](Search-and-Filtering)
- I need desktop-grade interactions (shortcuts, multi-select, drag/drop): [Drag Drop and Selection](Drag-Drop-and-Selection)
- I need a focused shortcut and desktop parity reference: [Keyboard Shortcuts and Desktop UX](Keyboard-Shortcuts-and-Desktop-UX)
- I need lazy loading with retries: [Async Lazy Loading](Async-Lazy-Loading)
- I need a prebuilt file tree or todo tree UI: [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
- I need sorting patterns and side-effect notes: [Sorting Strategy](Sorting-Strategy)
- I need custom icons and visual consistency guidance: [Icon Providers and Visual Customization](Icon-Providers-and-Visual-Customization)
- I need to persist expansion/selection state and react to mutations: [State Persistence and Events](State-Persistence-and-Events)
- I need a validation checklist and test strategy: [Testing and Quality](Testing-and-Quality)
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
