# API Reference

This page is a practical API map grouped by concern.

For generated symbol docs, use pub.dev:

- https://pub.dev/documentation/super_tree/latest/

## Models

### TreeNode<T>

Primary fields:

- `id`
- `data`
- `children`
- `parent`
- `isExpanded`
- `isSelected`
- `isNew`
- `canLoadChildren`
- `nodeState`
- `loadError`

Primary helpers:

- `depth`
- `hasChildren`
- `isRoot`
- `isLeaf`
- `copyWith(...)`

Notes:

- Prefer controller operations for structure changes.
- IDs must be unique across the tree.

### Prebuilt payloads

- `FileSystemItem`, `FileItem`, `FolderItem`
- `TodoItem`
- `SuperTreeData` (for generic capabilities such as `canHaveChildren`)

## Controller

### TreeController<T>

Construction:

- `TreeController({roots, sortComparator, loadChildren, onNodeRenamed, onNodeDeleted})`

Visibility and traversal:

- `roots`
- `flatVisibleNodes`
- `expandNode(...)`
- `collapseNode(...)`
- `expandAll()`
- `collapseAll()`
- `toggleNodeExpansion(...)`

Selection:

- `selectedNodeIds`
- `selectedNodeId`
- `setSelectedNodeId(...)`
- `toggleSelection(...)`
- `selectRange(...)`
- `selectNext()/selectPrevious()/selectFirst()/selectLast()`
- `deselectAll()`
- `getSelectedNodesInVisibleOrder(topLevelOnly: ...)`

Mutations:

- `addRoot(...)`
- `addChild(...)`
- `removeNode(...)`
- `moveNode(...)`
- `moveNodes(...)`
- `createNewRoot(...)`
- `createNewChild(...)`
- `renameNode(...)`

Filtering:

- `applyFilter(predicate: ..., matchedIndicesByNodeId: ...)`
- `clearFilter()`
- `hasActiveFilter`
- `getMatchedIndices(...)`
- `hasMatchedIndices(...)`

Lazy loading:

- `ensureNodeChildrenLoaded(...)`
- `canNodeLoadChildren(...)`
- `isNodeLoading(...)`
- `getNodeLoadError(...)`
- `hasNodeLoadError(...)`
- `getNodeState(...)`
- `getNodeAsyncState(...)`
- `clearNodeLoadError(...)`

Persistence and refresh:

- `toJson()`
- `fromJson(...)`
- `refresh()`

Diagnostics and events:

- `lastIntegrityIssue`
- `integrityIssuesByNodeId`
- `getIntegrityIssueForNode(...)`
- `clearIntegrityIssues()`
- `events` stream (`TreeNodeAddedEvent`, `TreeNodeRemovedEvent`, `TreeNodeMovedEvent`, `TreeNodeRenamedEvent`)

Lookup and ancestry:

- `findNodeById(...)`
- `isDescendantOf(...)`

## Search and Filtering

### TreeSearchController<T>

Construction:

- `TreeSearchController({treeController, labelProvider, baseFilter, searchMatcher, fuzzyMatcher, expansionBehavior, expansionStrategy, restoreExpansionOnClear})`

Operations:

- `search(...)`
- `clearSearch()`
- `query`
- `hasQuery`

### Filtering types

- `TreeNodeFilter<T>`
- `TreeSearchLabelProvider<T>`
- `TreeSearchMatcher<T>`
- `TreeFuzzyMatcher`
- `TreeFuzzyMatchResult`
- `TreeSearchExpansionBehavior`
- `FuzzyTreeFilter<T>`
- `TreeFilterKeywordRule<T>`

Helpers:

- `defaultTreeFuzzyMatcher(...)`
- `FuzzyTreeFilter.extensionSuffixMatcher(...)`
- `FuzzyTreeFilter.asSearchMatcher()`

## View and Widget Layer

### SuperTreeView<T>

Constructors:

- `SuperTreeView(...)`
- `SuperTreeView.separated(...)`

Key configuration:

- `controller` or `roots`
- `sortComparator`
- `style` (`TreeViewStyle`)
- `logic` (`TreeViewConfig<T>`)
- `prefixBuilder`
- `contentBuilder`
- `trailingBuilder`
- `contextMenuBuilder`
- `rootContextMenuBuilder`
- `labelProvider`
- `loadingExpansionBuilder`
- `expansionSlotSize`

### Supporting widgets

- `SuperTreeNodeWidget<T>`
- `TreeHighlightedLabel`
- `ContextMenuOverlay` and `ContextMenuItem`
- `TreeDragAndDropWrapper` with `TreeDragPayload<T>` and `NodeDropPosition`

## Configuration and Presets

- `TreeViewConfig<T>`
- `TreeViewStyle`
- `TreeSort` (`alphabetical`, `reverseAlphabetical`, `foldersFirst`, `composite`)
- `SuperTreeThemes` / `SuperTreeThemePreset`
- `FileSystemTreeTheme`
- Icon providers (`MaterialFileSystemIconProvider`, `CupertinoFileSystemIconProvider`)

## Prebuilt Widgets

- `FileSystemSuperTree`
- `TodoListSuperTree`

## Related Topics

- [Core Concepts](Core-Concepts)
- [TreeController Guide](TreeController-Guide)
- [Search and Filtering](Search-and-Filtering)
- [Prebuilt Widgets and Themes](Prebuilt-Widgets-and-Themes)
