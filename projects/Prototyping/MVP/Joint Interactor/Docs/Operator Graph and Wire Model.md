# Joint Interactor — Operator Graph and Wire Model

Joint Interactor represents documents as operators on a free-placement canvas and their relationships as wires. Unlike a fixed pipeline, the graph can express fan-out, fan-in, and alternate processing topologies. Each node owns editable content; a wire decides when and in which direction content moves.

## Wire resolution

Each wire stores five independent toggles: On, Off, Uni, Bi, and One-shot. Resolution follows the prototype’s precedence rules: Off disables flow; Bi includes both directions and subsumes Uni; On enables continuous watching and subsumes One-shot. With neither cadence toggle selected, a run is a single pulse; with neither direction toggle selected, flow is forward-only. The implementation resolves these combinations into five render/behavior shapes.

![Operator processing topologies](../Diagrams/Operator%20processing%20topologies.png)

The interface and document diagrams place the operator between input and output, while the comparator diagram explores alternative graph layouts. The eight-instruction diagram is a conceptual vocabulary map, not an indication that the Joint Interactor executes those instructions.

![Operator interface model](../Diagrams/Operator%20interface%20model.png)

- [Document interaction model](../Diagrams/Document%20interaction%20model.png)
- [Comparator topology options](../Diagrams/Comparator%20topology%20options.png)
- [Eight-instruction data model](../Diagrams/Eight-instruction%20data%20model.png)

## Safe data handling

The desktop prototype derives a separate export path for each operator and guards against overwriting original inputs. Live updates are debounced; transaction guards prevent recursive propagation loops in bidirectional graphs. In the browser showcase, exports are downloads and sample selection is confined to repository fixtures.

## Implementation references

- `flow.py` — Qt-free wire precedence and propagation logic.
- `operators.py`, `wires.py` — canvas objects and interactions.
- `live_sync.py` — debounced file-change handling.
- `export_paths.py`, `docx_write.py` — non-destructive export routing and Word output.

The graph is a prototype of configurable relationships, not a general workflow engine; supported document formats and execution semantics remain intentionally limited.
