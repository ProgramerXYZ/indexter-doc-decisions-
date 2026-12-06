# Indexing files and folders

## What does indexing do?

Indexing means walking through a folder and saving information about the entries Indexter finds.

The current implementation collects:
- the entry's path
- whether it is a directory
- its size
- its last-modified time

## Why save this information?

Once the information is stored in SQLite, Indexter can use it later instead of collecting every detail again for every query.

## What happens with inaccessible entries?

The intended behavior is to report problems clearly and continue when it is safe to do so. The current implementation's error handling is still being improved, so some traversal errors may not be reported correctly.

## Large folders

A prompt before scanning very large folders has been discussed, but it is not confirmed as implemented.
