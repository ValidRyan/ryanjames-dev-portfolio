# Relative Scope Boundary — Source Excerpt

**Source:** `Ideation/Docs/GO/GO Literacy 1.html`, “Structure” and “File rules.”

> “The folder is the boundary.”  
> “Relative paths only, relative to the containing folder.”

These early rules anticipated the bounded-reference model shown by the [system layer and function mapping](../Diagrams/System%20layer%20and%20function%20mapping.png). The current SAP Modifier applies the boundary to its root document folder and rejects paths that escape it before lookup.

**Historical distinction:** the source also proposed other file-placement and execution behaviors that are not part of this editor. The current implementation’s path policy is documented in [Structured Authoring and References](Structured%20Authoring%20and%20References.md).
