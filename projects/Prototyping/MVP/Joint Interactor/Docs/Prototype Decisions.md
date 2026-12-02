# Joint Interactor — Prototype Decisions

This note captures implementation decisions from the prototype’s development record, narrowed to the operator graph and its data-flow guarantees.

## A graph, not a fixed conversion pipeline

The early design treated a wire as a generic content-transfer relationship, not as a file-type conversion rule. That distinction changed the export policy: each operator writes to its own separate, same-type export by default, and the destination can be changed explicitly. Original source files are protected from in-place overwrite.

## Explicit, composable wire behavior

Five toggles remain independent rather than being forced into one exclusive mode. The resolution rules make combinations predictable: Off disables the wire; Bi includes both directions and subsumes Uni; On enables ongoing updates and subsumes One-shot. A bare wire provides one forward pulse. This reduces many toggle combinations to a small number of behavior shapes that can be tested and drawn distinctly.

## Editing and propagation

An operator’s editable panel is part of the graph, but an incoming update should not silently erase a user’s unfinished local edit. The desktop implementation tracks dirty content and still writes the received export while protecting the in-memory editing buffer. Live propagation also handles in-canvas edits directly; bidirectional updates are guarded against loops, and a change travels only from the already-designated source direction rather than guessing from typing activity.

These decisions keep the prototype focused on inspectable, user-directed data flow rather than attempting to become an automatic workflow engine.
