# Open engineering questions

- Should `init` only prepare storage, or also perform the initial scan?
- What should happen when Indexter is initialized more than once?
- Should a scan use one transaction or batches/checkpoints?
- Should an individual SQL insert failure abort indexing?
- What exact conditions make an error recoverable or fatal?
- How should non-UTF-8 paths be stored and logged?
- What should happen when modification time cannot be read or converted?
- Should symbolic links be followed?
- What qualifies as a very large directory?
- Which exclusions should be configurable?
- How should stale indexes be detected?
- What is the final CLI syntax for `search` and `find`?
- What should the TOML config file be named and where should it live?
- Should filesystem watching be added after reliable initial indexing?
