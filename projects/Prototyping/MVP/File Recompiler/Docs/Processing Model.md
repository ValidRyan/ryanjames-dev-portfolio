# File Recompiler — Processing Model

File Recompiler treats a task as a staged transformation: read source material, apply an explicitly selected instruction, expose an editable intermediate result (“midput”), then apply a second instruction and export. The intermediate stage is intentional: users can inspect and correct the result before the next operation.

## Flow and boundaries

The original prototype provides single-file and multi-file paths. The multi-file version keeps a separate editable midput for each input, applies the selected instructions uniformly, and offers combined or separate text exports. Word documents are read as text; the source document is not rewritten by the export path.

`Equivalate` passes text through unchanged. `Calculate` evaluates arithmetic expressions using a restricted syntax rather than executing arbitrary code. Copy, Paste, and Cut remain explicit “not implemented” operations. The browser showcase adapts file selection to its repository sample set and uses downloads instead of writing beside a source file.

## Diagrams

The component view describes visible input/output around an internal processing center; the mapping view places input, instruction, and output around an operator. Together they motivate keeping transformation stages distinct from the material being transformed.

![Data flow across processing components](../Diagrams/Data%20flow%20across%20processing%20components.png)

![Operator input-output mappings](../Diagrams/Operator%20input-output%20mappings.png)

The remaining diagrams detail the parser/operator relationship, encoding and decoding, and execution states:

- [Parser and operator relationship](../Diagrams/Parser%20and%20operator%20relationship.png)
- [Encoding and decoding flow](../Diagrams/Encoding%20and%20decoding%20flow.png)
- [Interaction execution states](../Diagrams/Interaction%20execution%20states.png)

## Implementation references

- `instructions.py` — instruction registry and restricted arithmetic evaluator.
- `docx_extract.py` — Word document text extraction.
- `app.py`, `app_ternary.py`, `app_multi.py` — successive single-, staged-, and multi-file interfaces.
- `multi_export.py` — labeled combined export formatting.

## Deliberate limits

The model is a demonstrator rather than a general-purpose conversion engine: the implemented operations are text-oriented, unsupported instructions report their status, and exports are text. The browser adaptation keeps imported content in session memory and does not modify repository files.
