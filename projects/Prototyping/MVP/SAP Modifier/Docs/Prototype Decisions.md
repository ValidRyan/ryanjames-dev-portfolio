# SAP Modifier — Prototype Decisions

This note preserves selected build decisions from the prototype’s development record, focused on structured authoring and safe reference inspection.

## Typed structure with honest execution boundaries

The eight keywords are parsed as typed lines with indentation supplying scope. References are explicit (`@path`) rather than inferred from ordinary prose, and the resolved tree distinguishes authored child lines from content reached through a reference. The Run action records that instruction execution is not implemented; it does not execute project content.

## Treat paths as untrusted input

Reference paths are checked as strings before lookup. The prototype rejects absolute and network paths, drive-letter paths, invalid or reserved names, and paths that escape the root document’s folder. Resolution has cycle detection and size/depth/node limits so malformed or highly branching references produce visible states instead of unbounded traversal.

The test fixtures exercise distinct outcomes—valid chains, shared descendants, cycles, missing references, blocked paths, and expansion limits. A shared descendant is not itself a cycle; only revisiting a reference already on the current ancestor chain is.

## Keep rendering separate from meaning

Formatting and embeds affect presentation, while counts, scope, references, and the Run log are derived from the underlying text. This keeps visual treatments from silently changing the document’s interpreted structure.
