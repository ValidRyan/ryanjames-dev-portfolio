# Folder Replication — Prototype Decisions

This note summarizes selected implementation decisions from the prototype’s development record. “Signal” means matching files; the complete store remains the reference view.

## Search as a view, not a mutation

The search surface is a pruned copy of the tree: matching files remain, together with the ancestor folders needed to reach them. The full tree stays visible separately, so filtering never hides or deletes source items. Matches are case-insensitive and include both filename and extracted file content.

## Deliberate navigation choices

- Folders are retained in search results because they lead to matching files; a folder’s own name is not independently treated as a result.
- The selected destination for new items follows the current folder in the complete tree. A folder opened in the temporary search view does not change where additions go.
- Deletion is available from the full tree only. Search results are a derived view, so deleting from that view would otherwise appear to work and then be undone by the next search refresh.
- Items preserve arrival order, and files are references to content rather than copies moved into a new store.

These are implementation choices that make the filtered pane predictable while preserving the distinction between navigating the collection and inspecting a query result. The tree remains in memory for the session; persistence, rename, and move operations are outside this prototype’s scope.
