# D-003 — Store each entry's own path

- **Status:** Arya reported the correction; verify in a fresh source review
- **Recorded:** 6 December 2026
- **Classification:** Correctness requirement

Inside the recursive walker, `path` represents the directory currently being scanned, while `path_m` represents the individual entry returned by the directory iterator.

The SQL row for an entry must store `path_m`, not `path`.

The inspected source had constructed `path_m` but passed `path` to the insert. Because `entries.path` is `UNIQUE`, inserting the same parent path for multiple children can cause SQLite uniqueness errors.

Arya reported changing the parameter to `path_m`. This is a reported local correction, not independently verified in a later commit.
