# File Recompiler — Prototype Decisions

This note preserves selected build decisions from the prototype’s development record. It focuses on choices reflected in the code, not the broader product ideation.

## From a direct pass-through to a reviewable pipeline

The first working slice proved document-to-text extraction and export. The next iteration made the middle stage explicit: `A → instruction → midput → instruction → C`. The midput is editable, so the user can inspect or correct intermediate output before the second transformation. The multi-file version keeps an independent midput per input while sharing the selected instructions across rows.

## Safety and failure handling

Arithmetic was deliberately limited to numeric literals and a small set of operators. A review found that a very large exponent could consume excessive time or memory; the evaluator now estimates integer-power result size before computing it. Unsupported expressions remain unchanged instead of being executed as code.

Multi-file export also received two important safeguards: duplicate inputs are skipped to prevent duplicate output collisions, and partial separate-export failures report which files were already written. The browser adaptation avoids source-adjacent writes altogether by downloading results.

## Scope

The prototype tests a text-oriented transformation workflow, not full Word document fidelity or a general conversion framework. Word input is reduced to paragraph text; unsupported operations remain clearly unimplemented. The staged UI and honest limits are part of the proof, not placeholders for hidden behavior.
