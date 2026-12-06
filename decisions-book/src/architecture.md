# Architecture

This chapter describes the implementation's architectural shape as observed in the source. It is a snapshot rather than a permanent architecture contract.

The inspected source is divided into CLI parsing, commands, database, models, and utility modules. SQLite is accessed through `rusqlite`.
