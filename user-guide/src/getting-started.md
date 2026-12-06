# Getting started

Indexter is still being developed, so exact installation and command instructions may change.

## Before you start

You will need a build or release of Indexter that includes the command you want to use.

## The local data directory

The current implementation creates a hidden directory named `.indexter` in the working directory. It stores Indexter's SQLite database there.

A hidden directory may not appear in a normal file listing unless hidden files are shown.

## A note about commands

The project is still finalizing the exact responsibilities of `init` and `index`. Do not assume that a command works just because its name is recognized by the parser. See [Feature availability](feature-status.md).
