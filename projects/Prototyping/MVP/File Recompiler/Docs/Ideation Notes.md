# File Recompiler — Ideation Source Notes

Curated excerpt from `projects/Ideation/Docs/The Bridge files.html`, “Program MVP in three steps.” The source tracks the prototype’s development; this excerpt uses the public portfolio name and omits unrelated product ideation.

## Prototype progression

1. **Pass-through:** one Word document is extracted to text and exported unchanged, proving the smallest run-once input/output path.
2. **Two-stage transformation:** the pipeline becomes `A → instruction → midput → instruction → C`. The midput is editable. `Calculate` uses a restricted arithmetic evaluator rather than dynamic code execution.
3. **Multi-file handling:** each input receives its own editable row; output can be combined into one labeled text file or downloaded separately.

## Decisions learned through review

- Large integer powers need a resource bound; a pre-computation size check prevents a tiny expression from requesting an impractically large result.
- Repeated inputs must not silently collide with the same output destination.
- A partial failure during separate exports should identify outputs already completed instead of appearing all-or-nothing.

These decisions match the diagrams’ progression from parser/operator mapping to distinct execution stages and observable input/output. The current browser adaptation uses downloads and does not write beside source files.

Related diagrams: [data flow](../Diagrams/Data%20flow%20across%20processing%20components.png), [parser/operator relationship](../Diagrams/Parser%20and%20operator%20relationship.png), [execution states](../Diagrams/Interaction%20execution%20states.png), [encoding flow](../Diagrams/Encoding%20and%20decoding%20flow.png), and [operator mapping](../Diagrams/Operator%20input-output%20mappings.png).
