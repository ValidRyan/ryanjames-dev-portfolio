# Folder Replication — Content Sieve

Folder Replication explores browsing a hierarchy by what files contain, not only by where they are named. A live query tests each file’s name and extracted text; matching files remain visible along with only the ancestor folders needed to reach them. The complete tree remains available as the unfiltered view.

## Model and behavior

The data model is an ordered, nested tree of folders and file references. Insertions preserve arrival order. Search is case-insensitive substring matching, and the result is a pruned copy: searching never mutates or reorders the source tree. Text content is read from supported text and Word documents; a read failure on one file does not prevent other files from being searched.

The prototype’s key distinction is between signal (matching files) and noise (the rest of the full collection). The diagram’s central data column is therefore treated as the material being sifted, rather than as a second tree or a separate storage service.

![Signal-noise filtering model](../Diagrams/Signal-noise%20filtering%20model.png)

## Implementation references

- `store_model.py` — ordered tree, add/delete operations, and non-mutating `sieve()`.
- `content_read.py` — text extraction by file type.
- `rows.py` — hierarchical row-stack browsing and pruned-result display.
- `app_store.py` — current-folder selection, controls, and application shell.

## Deliberate limits

The prototype is session-only: it does not persist or save the tree. Rename and move-between-folder operations are out of scope. The browser showcase uses an in-memory tree and repository-provided sample files; it does not crawl a visitor’s device.
