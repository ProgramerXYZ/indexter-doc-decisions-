# D-004 — Separate error-log database

- **Status:** Present in inspected source
- **Classification:** Architecture / implementation observation

The inspected implementation uses `.indexter/indexter-logs.db` separately from the primary index.

The schema includes path, operation, error text, occurrence time, source location, function, and action taken.

Two mismatches were found in the inspected implementation:
1. `err_log()` accepts source-location and function arguments but does not include them in its SQL insert.
2. The helper uses `path.to_str().unwrap()`, which can panic for non-UTF-8 paths.

The insert-error path prints `[FATAL] [STOPPED]` but does not actually stop the recursive scan. Severity text and control flow must agree.
