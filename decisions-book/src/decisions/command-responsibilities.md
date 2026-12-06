# D-005 — CLI command responsibilities

- **Status:** Partly unresolved
- **Classification:** Design direction

The intended distinction discussed for commands is:

| Command | Intended responsibility |
|---|---|
| `init` | Prepare the local Indexter data directory/database |
| `index` | Scan filesystem entries and save/update metadata |
| `search` | Query the persistent Indexter index |
| `find` | Search the live filesystem without relying on the saved index |

There is a historical ambiguity: an earlier description also called `indexter init` the initial full scan and database creation command. The final contract for `init` versus `index` needs Arya's explicit confirmation.

In the inspected `main.rs`, command detection existed, but execution called the init handler unconditionally. Parsing a command is not the same as dispatching it correctly.
