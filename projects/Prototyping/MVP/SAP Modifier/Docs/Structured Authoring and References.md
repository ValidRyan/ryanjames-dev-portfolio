# SAP Modifier — Structured Authoring and References

SAP Modifier is a text-first project-structuring concept. It combines ordinary prose, typed instructions, indentation-based scope, formatting, and references to related files. The editor makes the authored text the source of truth; the adjacent tree is a read-only interpretation of its structure and references.

## Layers and instruction model

The system-layer diagram distinguishes the outer system and its temporal input/output context from internal processing and post-processing potential. The instruction relationship diagram connects input data, instruction, output data, goals, limits, understanding, and knowledge. These are conceptual relationships; they do not imply that the prototype autonomously executes project work.

![System layer and function mapping](../Diagrams/System%20layer%20and%20function%20mapping.png)

![Instruction relationship model](../Diagrams/Instruction%20relationship%20model.png)

Eight recognized line keywords form the prototype grammar: Phrase, Limits, Meaning, Goals, Respond, Understanding, Info, and Knowledge. Indentation defines parent-child scope. Blank and comment lines are ignored for scope; malformed or misplaced lines are surfaced as noise or structural diagnostics instead of being silently interpreted.

## Reference resolution and safety

References use relative paths rooted at the current document’s folder. The resolver rejects absolute, drive, UNC/network, traversal-outside-root, reserved-device, and invalid-name paths before lookup. It displays references as a bounded, read-only tree with explicit states such as `ok`, `broken`, `blocked`, `cycle`, `structural`, and `truncated`. Referenced code or documents are not executed. Run records “not implemented yet” for each recognized instruction.

The `.mwrite` document format stores structured text and formatting metadata. Browser demonstrations keep data in memory and use downloads for exports rather than directly writing to the visitor’s files.

## Implementation references

- `write_grammar.py` — line classification, counts, and iterative scope-tree parsing.
- `write_paths.py` — reference syntax policy and safe resolution.
- `write_resolve.py` — bounded recursive interpretation and explicit states.
- `write_model.py`, `write_format.py` — document model and `.mwrite` validation/serialization.
- `write_editor.py`, `write_tree.py`, `app_write.py` — editing, read-only tree, and application shell.

## Deliberate limits

Instruction execution, arbitrary external paths, and general-purpose code execution are out of scope. Reference resolution is for inspection and project organization; its boundary and result limits are core safety properties, not incidental UI restrictions.
