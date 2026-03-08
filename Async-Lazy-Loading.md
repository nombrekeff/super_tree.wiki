# Async Lazy Loading

This page covers lazy-loading behavior with `TreeController.loadChildren` and node async state.

## 1. When to Use Lazy Loading

Use lazy loading when:

- Tree size is very large.
- Child data is remote.
- Child data is expensive to compute.

Use eager loading when tree size is bounded and latency must be minimal.

## 2. Required Node Setup

Mark lazy nodes with:

- `canLoadChildren: true`
- `children: []` (or omitted)

Controller setup:

```dart
final TreeController<FileSystemItem> controller = TreeController<FileSystemItem>(
  roots: roots,
  loadChildren: loadChildren,
);
```

## 3. Runtime Loading Flow

`toggleNodeExpansion(node)` behavior:

1. If collapsed, controller checks if loading is needed.
2. `ensureNodeChildrenLoaded(node)` runs.
3. Node enters `loading` state.
4. Callback returns children or throws error.
5. On success, children are indexed and attached.
6. On failure, node enters `error` state and captures `loadError`.

## 4. Async State APIs

- `getNodeAsyncState(nodeId)`
- `isNodeLoading(nodeId)`
- `hasNodeLoadError(nodeId)`
- `getNodeLoadError(nodeId)`
- `clearNodeLoadError(nodeId)`

Use these to render loading spinners, error badges, and retry actions.

## 5. UI Patterns

Recommended row patterns:

- Expansion area:
  - Use `loadingExpansionBuilder` for custom loading visuals.
- Trailing area:
  - Show retry action when `hasError`.
- Content area:
  - Keep label readable while loading/error signals are present.

## 6. Retry Strategy

Typical retry handler:

1. `clearNodeLoadError(id)`
2. `ensureNodeChildrenLoaded(node)`
3. Expand if children now exist

Ensure retry is idempotent and safe under repeated clicks.

## 7. Failure Modes to Validate

- Callback throws once then succeeds (transient network failure).
- Callback returns duplicate IDs (should surface error and reject).
- Node removed while load is in flight (controller must remain stable).
- Rapid repeated expand taps while loading (should not create concurrent duplicate loads).

## 8. Example Reference

See `example/lib/examples/async_lazy_loading_example.dart` for:

- Simulated delayed loads.
- One-time failure scenario (`packages` node).
- Retry button wiring.
- Optional custom loading indicator toggle.

## Related Topics

- [TreeController Guide](TreeController-Guide)
- [Troubleshooting](Troubleshooting)
- [Testing and Quality](Testing-and-Quality)
