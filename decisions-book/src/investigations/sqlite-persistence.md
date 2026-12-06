# Investigation — SQLite persistence and unexpected errors

- **Opened:** 6 December 2026
- **Repository inspected:** `ProgramerXYZ/Indexter`, `main`
- **Scope:** Insert parameters, SQLite constraints, logging, and persistence

## Reported symptom

Arya reported that many errors appeared even when there did not seem to be filesystem errors.

## Concrete cause found in inspected source

The recursive walker built `path_m = entry.path()` but used `path` in the SQL insert. `path` is the parent directory; `path_m` is the entry being processed.

Since the `entries.path` column is unique, repeated parent paths can cause SQLite constraint violations even when filesystem metadata reads succeed.

## Reported correction

Arya said the insertion parameter was changed to `path_m`. Verify the current repository source before treating the fix as confirmed.

## Verification plan

1. Confirm the insert uses `path_m`.
2. Index a small directory tree with several files and nested directories.
3. Read the rows back and verify every stored path.
4. Exit Indexter and query the database from a new process.
5. Run indexing again and inspect duplicate handling.
6. Inspect the log database and compare logged severity with actual control flow.
7. Test what happens when one insert fails inside the transaction.

## Other questions

- Does repeated initialization append duplicate `index_info` rows?
- Should re-indexing replace, update, or preserve existing records?
- Should the scan use one transaction or batches/checkpoints?
- How should interrupted scans be represented?

The pipeline to test is:

```text
filesystem traversal
  -> metadata extraction
  -> SQL parameter construction
  -> SQLite insert
  -> transaction commit
  -> read-back from a new process
```
