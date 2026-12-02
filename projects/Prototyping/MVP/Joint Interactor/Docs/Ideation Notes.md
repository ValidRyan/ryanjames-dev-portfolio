# Joint Interactor — Ideation Source Notes

Curated excerpt from `projects/Ideation/Docs/The Bridge files.html`, “Doc MVP: five switches, five shapes.” The source records the design rationale; the public project name is used here and unrelated concepts are excluded.

## Five independent controls

The wire’s five toggles—On, Off, Uni, Bi, and One-shot—are combinable rather than mutually exclusive. Their resolution rules are:

- **Off** takes priority and disables flow.
- **Bi** includes both directions and supersedes **Uni**.
- **On** enables ongoing updates and supersedes **One-shot**.

The key decision was to represent toggle combinations as a small set of resolved behaviors, rather than inventing a missing sixth control or treating every combination as a separate mode. That gives the interface stable wire shapes while preserving the independent settings.

The topology and interface diagrams show why this model belongs to a graph of operators rather than a single linear conversion lane. The implementation adds explicit transaction guards for bidirectional propagation.

Related diagrams: [wire topologies](../Diagrams/Operator%20processing%20topologies.png), [operator interface](../Diagrams/Operator%20interface%20model.png), [comparator topologies](../Diagrams/Comparator%20topology%20options.png), [document interaction](../Diagrams/Document%20interaction%20model.png), and [instruction data model](../Diagrams/Eight-instruction%20data%20model.png).
