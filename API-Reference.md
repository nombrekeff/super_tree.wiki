# API Reference

This page is a task-first API map for day-to-day use.

Generated API docs: https://pub.dev/documentation/super_tree/latest/

## Quick Tasks

### Select and expand a node

```dart
controller.setSelectedNodeId('readme_md');
controller.expandNode(controller.findNodeById('src')!);
```

### Search with highlight metadata

```dart
final TreeSearchController<FileSystemItem> search = TreeSearchController<FileSystemItem>(
	treeController: controller,
	labelProvider: (FileSystemItem item) => item.name,
	expansionBehavior: TreeSearchExpansionBehavior.expandMatchesAndAncestors,
);

search.search('.dart');
```

### Persist and restore UI state

```dart
final Map<String, dynamic> snapshot = controller.toJson();
controller.fromJson(snapshot);
```

### React only to structural mutations

```dart
controller.events.listen((TreeEvent<FileSystemItem> event) {
	switch (event) {
		case TreeNodeAddedEvent<FileSystemItem>():
		case TreeNodeMovedEvent<FileSystemItem>():
		case TreeNodeRemovedEvent<FileSystemItem>():
		case TreeNodeRenamedEvent<FileSystemItem>():
			persistTree();
	}
});
```

## Core Types

### `TreeNode<T>`

Use for node identity, hierarchy, and node-level UI state.

- Key fields: `id`, `data`, `children`, `parent`, `isExpanded`, `isSelected`, `isNew`.
- Async fields: `canLoadChildren`, `nodeState`, `loadError`.
- Helpers: `depth`, `hasChildren`, `isRoot`, `isLeaf`, `copyWith(...)`.

### Prebuilt payloads

- `FileSystemItem`, `FileItem`, `FolderItem`
- `TodoItem`
- `SuperTreeData` for shared fields like `canHaveChildren`

## Controller APIs

### `TreeController<T>` constructor

- `TreeController({roots, sortComparator, loadChildren, onNodeRenamed, onNodeDeleted})`

### Visibility and traversal

- State: `roots`, `flatVisibleNodes`
- Methods: `expandNode(...)`, `collapseNode(...)`, `expandAll()`, `collapseAll()`, `toggleNodeExpansion(...)`

### Selection

- State: `selectedNodeIds`, `selectedNodeId`
- Methods: `setSelectedNodeId(...)`, `toggleSelection(...)`, `selectRange(...)`, `deselectAll()`
- Keyboard helpers: `selectNext()`, `selectPrevious()`, `selectFirst()`, `selectLast()`
- Bulk helper: `getSelectedNodesInVisibleOrder(topLevelOnly: ...)`

### Mutations

- Add: `addRoot(...)`, `addChild(...)`, `createNewRoot(...)`, `createNewChild(...)`
- Edit: `renameNode(...)`
- Remove: `removeNode(...)`
- Move: `moveNode(...)`, `moveNodes(...)`

### Filtering and highlights

- Methods: `applyFilter(predicate: ..., matchedIndicesByNodeId: ...)`, `clearFilter()`
- State: `hasActiveFilter`
- Highlight helpers: `getMatchedIndices(...)`, `hasMatchedIndices(...)`

### Lazy loading

- Load methods: `ensureNodeChildrenLoaded(...)`, `canNodeLoadChildren(...)`
- Node state: `getNodeState(...)`, `getNodeAsyncState(...)`, `isNodeLoading(...)`
- Error handling: `getNodeLoadError(...)`, `hasNodeLoadError(...)`, `clearNodeLoadError(...)`

### Persistence and maintenance

- Persistence: `toJson()`, `fromJson(...)`
- Refresh after in-place data edits: `refresh()`

### Diagnostics and events

- Integrity: `lastIntegrityIssue`, `integrityIssuesByNodeId`, `getIntegrityIssueForNode(...)`, `clearIntegrityIssues()`
- Typed events stream: `events` with `TreeNodeAddedEvent`, `TreeNodeRemovedEvent`, `TreeNodeMovedEvent`, `TreeNodeRenamedEvent`

### Lookup and ancestry

- `findNodeById(...)`
- `isDescendantOf(...)`

## Search APIs

### `TreeSearchController<T>`

- Constructor:
	- `TreeSearchController({treeController, labelProvider, baseFilter, searchMatcher, fuzzyMatcher, expansionBehavior, expansionStrategy, restoreExpansionOnClear})`
- Main methods: `search(...)`, `clearSearch()`
- State: `query`, `hasQuery`

### Search/filter types

- `TreeNodeFilter<T>`
- `TreeSearchLabelProvider<T>`
- `TreeSearchMatcher<T>`
- `TreeFuzzyMatcher`
- `TreeFuzzyMatchResult`
- `TreeSearchExpansionBehavior`
- `FuzzyTreeFilter<T>`
- `TreeFilterKeywordRule<T>`

### Helpers

- `defaultTreeFuzzyMatcher(...)`
- `FuzzyTreeFilter.extensionSuffixMatcher(...)`
- `FuzzyTreeFilter.asSearchMatcher()`

## Widget Layer APIs

### `SuperTreeView<T>`

- Constructors: `SuperTreeView(...)`, `SuperTreeView.separated(...)`
- Data source: `controller` or `roots`
- Behavior: `logic` (`TreeViewConfig<T>`), `sortComparator`
- Style: `style` (`TreeViewStyle`)
- Row builders: `prefixBuilder`, `contentBuilder`, `trailingBuilder`
- Menus: `contextMenuBuilder`, `rootContextMenuBuilder`
- Search label integration: `labelProvider`
- Lazy loading UI: `loadingExpansionBuilder`, `expansionSlotSize`

### Supporting widgets

- `SuperTreeNodeWidget<T>`
- `TreeHighlightedLabel`
- `ContextMenuOverlay`, `ContextMenuItem`
- `TreeDragAndDropWrapper`, `TreeDragPayload<T>`, `NodeDropPosition`

## Config and Presets

- `TreeViewConfig<T>`
- `TreeViewStyle`
- `TreeSort`: `alphabetical`, `reverseAlphabetical`, `foldersFirst`, `composite`
- `SuperTreeThemes`, `SuperTreeThemePreset`
- `FileSystemTreeTheme`
- Icon providers: `MaterialFileSystemIconProvider`, `CupertinoFileSystemIconProvider`

## Prebuilt Widgets

- `FileSystemSuperTree`
- `TodoListSuperTree`

## Technical Deep Dive

- [TreeController Guide](TreeController-Guide)
- [Search and Filtering](Search-and-Filtering)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [Sorting Strategy](Sorting-Strategy)
- [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
