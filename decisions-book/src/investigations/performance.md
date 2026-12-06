# Performance notes

Arya reported an indexing run against a folder described as approximately 8 GB taking around 49 minutes and 15 seconds. The same message contained an unclear memory-unit figure (`9.8 md`), so that number is not a verified benchmark.

A repeatable benchmark should record:
- exact dataset and number of entries
- operating system and storage device
- Indexter commit/version
- elapsed time
- peak memory with a clear unit
- resulting database size
- warm/cold cache conditions

Arya also discussed prompting before scanning very large directories, showing the directory path and asking whether to continue. This remains a proposal; no threshold or implementation was confirmed.
