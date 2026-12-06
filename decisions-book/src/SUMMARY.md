# Indexter Engineering Decisions

[Title Page](title-page.md)
[Introduction](intro.md)

- [Project context](project-context/index.md)
  - [Project overview](project-context/overview.md)
  - [Architecture at a glance](project-context/architecture.md)

- [Architecture decisions](decisions/index.md)
  - [D-001: Rust CLI project](decisions/001-rust-cli.md)
  - [D-002: Local SQLite index](decisions/002-local-sqlite.md)
  - [D-003: Store each entry's own path](decisions/003-entry-paths.md)
  - [D-004: Separate error-log database](decisions/004-error-logging.md)
  - [D-005: Command responsibilities](decisions/005-cli-responsibilities.md)
  - [D-006: TOML configuration and async direction](decisions/006-config-async.md)

- [Engineering investigations](investigations/index.md)
  - [SQLite persistence and unexpected errors](investigations/persistence.md)
  - [Performance notes](investigations/performance.md)

- [Experiments](experiments/index.md)

- [Appendix](appendix/index.md)
  - [Open questions](open-questions.md)
