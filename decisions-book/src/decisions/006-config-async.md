# D-006 — TOML configuration and future async direction

- **Status:** TOML choice accepted; async deferred
- **Classification:** Configuration decision / future direction

Arya chose TOML for Indexter's configuration format. The exact filename, location, schema, defaults, and precedence rules remain undecided.

Async Rust was discussed as a future optimization after learning async Rust and measuring the current synchronous implementation. Async is not a requirement for the current implementation and should not be introduced without a concrete performance reason.
