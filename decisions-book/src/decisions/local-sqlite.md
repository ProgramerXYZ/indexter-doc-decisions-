# D-002 — Project-local SQLite index

- **Status:** Accepted direction; present in inspected source
- **Classification:** Architecture decision

Indexter uses SQLite through `rusqlite` for persistent filesystem metadata. The database is stored in a hidden `.indexter` directory, following the project-local approach discussed as being similar to Git's repository-local data.

The inspected source opened `.indexter/indexter.db`. An earlier discussion used `.indexter/index.db`; the inspected implementation uses `indexter.db`.

The inspected `Cargo.toml` used:

```toml
rusqlite = { version = "0.40.2", features = ["bundled"] }
```

Direct SQL through `rusqlite` is used. Repeated initialization behavior, schema migrations, and transaction batching remain engineering questions.
