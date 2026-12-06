# D-001 — Rust CLI project

- **Status:** Established project direction
- **Classification:** Project decision

Indexter is being developed as a filesystem command-line tool written in Rust.

Rust and Cargo therefore form the core implementation and build environment. The project is organized into modules for CLI parsing, commands, database access, models, and terminal utilities.

Clap was recommended during an earlier discussion, but the repository snapshot inspected on 6 December 2026 did not list Clap as a dependency. Do not assume the migration was completed without checking the current source.
