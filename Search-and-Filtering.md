# Search and Filtering

This page documents how query filtering works in `super_tree`, including matcher composition, expansion behavior, and edge cases.

## 1. Components Involved

- `TreeSearchController<T>` orchestrates query lifecycle.
- `TreeController<T>` receives filter predicate and match metadata.
- `FuzzyTreeFilter<T>` composes keyword rules, custom matchers, and fuzzy fallback.
- `TreeHighlightedLabel` renders match highlights from matched indices.

## 2. Query Lifecycle

When `search(query)` is called:

1. Query is trimmed.
2. If entering search mode (previous query empty), expansion snapshot is captured.
3. Matches are computed over all nodes (respecting optional `baseFilter`).
4. Expansion strategy is applied.
5. Filter is applied to the tree controller with `matchedIndicesByNodeId`.

When clearing search:

- Query is reset.
- If `baseFilter` exists, it is re-applied. Otherwise filter is cleared.
- Expansion snapshot is restored when `restoreExpansionOnClear` is true.

## 3. Expansion Behavior Options

`TreeSearchExpansionBehavior`:

- `none`: do not change expansion state.
- `expandMatches`: expand matched nodes that have children.
- `expandAncestors`: ensure path to matches is visible.
- `expandMatchesAndAncestors`: combines both.

Use `expansionStrategy` for full custom logic.

## 4. Matching Strategies

### Default

`defaultTreeFuzzyMatcher` performs ordered-character matching and returns:

- Match score (lower is better)
- Matched character indices for highlight rendering

### Composed with FuzzyTreeFilter<T>

`FuzzyTreeFilter` evaluates in this order:

1. `keywordRules`
2. `customMatchers`
3. `fuzzyMatcher`

This keeps domain terms explicit while preserving fuzzy fallback.

## 5. Keyword Rules

Use `TreeFilterKeywordRule<T>` for domain semantics.

Example patterns:

- Todo status terms (`done`, `open`)
- File terms (`folder`, `binary`, `generated`)
- Permission terms (`granted`, `blocked`)

## 6. Custom Matchers

Use custom matchers for specialized terms.

Built-in helper:

- `FuzzyTreeFilter.extensionSuffixMatcher(...)`

Example use:

- File trees: `.dart`, `.md`, `.yaml` suffix matching

## 7. Base Filters

`TreeSearchController.baseFilter` is useful when search should only apply inside an existing subset.

Examples:

- Hide archived nodes globally, search only active ones.
- Limit search to selected project subtree.

## 8. No-Match UX

When query has no matches:

- `flatVisibleNodes` may be empty.
- UI should present a visible recovery action (`Clear search`).
- Keep query visible so users understand current filter state.

## 9. Repeated Action and Edge Cases

Validate:

- Reopening search repeatedly does not leak focus state.
- Clearing search repeatedly is idempotent.
- Query with leading/trailing spaces behaves as expected (trimmed).
- Query changes during drag/rename do not corrupt selection.

## 10. Recommended UI Contract

- Always show current query when search is visible.
- Show clear button only when query non-empty.
- Provide keyboard close (`Esc`) and open (`Ctrl/Cmd+F`).
- Use highlight metadata to reinforce why rows are visible.

## Related Topics

- [TreeController Guide](TreeController-Guide)
- [Drag Drop and Selection](Drag-Drop-and-Selection)
- [File System Explorer](File-System-Explorer)
- [Todo List Tree](Todo-List-Tree)
