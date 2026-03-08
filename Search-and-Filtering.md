# Search and Filtering

Use `TreeSearchController<T>` when you need query filtering, highlight metadata, and predictable expand/restore behavior.

## Quick Start

```dart
final TreeSearchController<FileSystemItem> searchController = TreeSearchController<FileSystemItem>(
	treeController: controller,
	labelProvider: (FileSystemItem item) => item.name,
	expansionBehavior: TreeSearchExpansionBehavior.expandMatchesAndAncestors,
);

searchController.search('read');
searchController.clearSearch();
```

## 1. How search works

When `search(query)` runs:

1. The query is trimmed.
2. Expansion state is snapshotted on first non-empty query.
3. Matches are computed across nodes.
4. Expansion behavior is applied.
5. Filter + `matchedIndicesByNodeId` are applied to `TreeController`.

When `clearSearch()` runs:

- query is reset,
- base filter is restored (if configured),
- previous expansion state is restored (when `restoreExpansionOnClear` is `true`).

## 2. Expansion behavior options

`TreeSearchExpansionBehavior`:

- `none`
- `expandMatches`
- `expandAncestors`
- `expandMatchesAndAncestors`

Use `expansionStrategy` when you need custom expansion logic.

## 3. Matching strategies

Default matcher:

- `defaultTreeFuzzyMatcher(...)`

Composable matcher pipeline:

- `FuzzyTreeFilter<T>` checks `keywordRules`, then `customMatchers`, then fuzzy fallback.

Example with extension matching:

```dart
final FuzzyTreeFilter<FileSystemItem> filter = FuzzyTreeFilter<FileSystemItem>(
	customMatchers: <TreeNodeQueryMatcher<FileSystemItem>>[
		FuzzyTreeFilter.extensionSuffixMatcher<FileSystemItem>(
			nodePredicate: (TreeNode<FileSystemItem> node) => node.data.isFile,
		),
	],
);

final TreeSearchController<FileSystemItem> searchController = TreeSearchController<FileSystemItem>(
	treeController: controller,
	labelProvider: (FileSystemItem item) => item.name,
    // set searchMatcher
	searchMatcher: filter.asSearchMatcher(),
);
```

## 4. Base filters

Use `baseFilter` when search should run only inside an existing subset.

Examples:

- hide archived nodes globally,
- search only active tasks,
- limit to a specific project tree.

## 5. No-match UX

When no rows match:

- keep the query visible,
- show a clear recovery action (`Clear search`),
- avoid silent empty panels with no explanation.

## 6. Side-effect checks

Validate these flows:

- repeated open/close search actions,
- repeated `clearSearch()` calls,
- search while drag and rename are active,
- filtered visibility changes that affect range selection order.

## Technical Deep Dive

- [TreeController Guide](TreeController-Guide)
- [API Reference](API-Reference)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [State Persistence and Events](State-Persistence-and-Events)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
