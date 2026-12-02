# SAP Modifier — Ideation Source Notes

Curated excerpt from `projects/Ideation/Docs/The Bridge files.html`, “Write MVP: the folder is the boundary.” The source’s broader product history is not reproduced here.

## Scoped references

A reference is authored as a typed instruction line with a relative path, for example `Phrase: @notes/intro.mwrite`. Indentation supplies the nesting relationship. A reference must resolve inside the root document’s folder; path checks happen before file access.

This boundary makes references inspectable without turning a text document into an unrestricted filesystem browser. The diagrams’ instruction relationships and system layers provide the conceptual structure; the implementation keeps execution separate and does not run referenced files.

Related diagrams: [instruction relationship model](../Diagrams/Instruction%20relationship%20model.png) and [system layer and function mapping](../Diagrams/System%20layer%20and%20function%20mapping.png).
