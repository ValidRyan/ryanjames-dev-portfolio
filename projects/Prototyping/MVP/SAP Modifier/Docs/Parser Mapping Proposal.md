# Parser Mapping Proposal — Source Excerpt

**Source:** `Ideation/Docs/Brainstorming 8.md`, “Processing shapes and the atomicity principle.”

> “A single operation cannot be both deterministic and generative in the same step.”

The source treats parsing and execution as separable responsibilities and emphasizes being able to trace how an output was produced. That principle relates to the [system layer and function mapping](../Diagrams/System%20layer%20and%20function%20mapping.png), while the prototype keeps the boundary simple: it classifies lines and resolves references, but Run reports that instruction execution is not implemented.

**Historical distinction:** the source’s proposed port mappings are not the parser’s current grammar or an implementation requirement.
