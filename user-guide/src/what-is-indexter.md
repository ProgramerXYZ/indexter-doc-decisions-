# What is Indexter?

Indexter is a command-line tool written in Rust that is being built to help you work with files and folders.

Its main idea is to create a saved list (an **index**) of files and folders. The index stores information such as each entry's path, size, whether it is a directory, and its last-modified time.

Think of an index like a catalogue in a library: instead of checking every shelf from scratch whenever you want to find a book, you can look through the catalogue.

## Why create an index?

If you search the same large folder repeatedly, a saved index may make it possible to look up stored information without walking through every directory again.

The index can become out of date when files change, so Indexter will need a way to refresh or update it.

## What is the difference between `search` and `find`?

The intended distinction is:
- `search` looks through Indexter's saved index.
- `find` looks through the filesystem directly.

These commands are design goals; consult the feature-status page for implementation status.
