# Troubleshooting

## Indexing reports database errors

A file's metadata can be read successfully while saving its row to SQLite still fails. For example, inserting a repeated path can violate a database uniqueness constraint.

If you encounter this, preserve the error message and report the Indexter version/commit you are using.

## Some folders are skipped

Access permissions can prevent Indexter from reading a directory or its metadata. Error reporting is still being improved, so the output may not always explain every skipped entry.

## Does my index survive after closing Indexter?

The database is intended to persist under `.indexter`. This should be verified by reopening Indexter or querying the database after the process exits.

## Where can I report a problem?

Use the Indexter project repository and include:
- the command you ran
- the folder you were indexing (avoid sharing private paths)
- the full error text
- your Indexter version or commit
