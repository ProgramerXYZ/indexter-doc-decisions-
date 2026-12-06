# Initializing Indexter

## What does initialization mean?

Initialization prepares a directory for Indexter by creating its local data area and setting up the database.

The current source implementation creates `.indexter` and opens `.indexter/indexter.db`, as well as a separate log database.

## Is initialization the same as indexing?

The project has not finalized this distinction yet. Earlier design discussions described `init` as performing the first full scan, while another intended command layout gives scanning to `index`.

For now, check the version of Indexter you are using and its actual command behavior. This page will be updated when the command contract is settled.
