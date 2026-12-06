# Feature availability

This page prevents planned features from being mistaken for finished features. Status reflects the source snapshot inspected on 6 December 2026 and should be refreshed against the current code before each release.

| Feature | Status in inspected snapshot |
|---|---|
| Recursive filesystem traversal | Present |
| Basic metadata collection | Present |
| SQLite database storage | Present; an incorrect entry-path parameter was found and Arya reported correcting it |
| Progress spinner | Present |
| Separate error-log database | Present; some log fields are not written |
| Complete traversal error reporting | Incomplete |
| Reliable fatal-error handling | Incomplete |
| `search` against the saved index | Not verified as implemented |
| Live `find` command | Not verified as implemented |
| TOML configuration | Chosen, implementation not verified |
| Prompt for very large folders | Proposal |
| Filesystem watcher | Future idea |
| Async indexing | Deferred exploration |

A feature should be marked complete only after its behavior is implemented and tested.
