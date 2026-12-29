# FastAPI / Public benchmark / Boundary graph

![Rules with normal and negative branches](docs/assets/boundary-matrix-graph.svg)

[SVG](docs/assets/boundary-matrix-graph.svg) · [Editable Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas) · [Graph data](docs/graph-scenarios.json)

Green identifies normal scenarios and pink identifies negative scenarios. Colors do not mean pass or fail. Thin links group related catalog entries and do not indicate execution order.

Dashed, hollow branches are PLANNED. Solid branches link to existing public summaries, demo source or a recorded trace. They do not claim a fresh execution.

This public graph uses only information already present in the case README. Full MatrixBound code, private matrices and internal automation remain excluded.

## Rule entries

### MUTATION-CONTROL

The same regression suite should distinguish the baseline and seeded faults.

Published benchmark reports ten baseline passes and all five faults detected. No new vulnerability claim.

| Branch | Scenario | Expected | Basis |
| --- | --- | --- | --- |
| normal | Baseline application. | All ten baseline tests pass. | PUBLIC SUMMARY |
| negative | Application with five deliberate faults. | The suite detects the seeded faults. | PUBLIC SUMMARY |

[Source](https://github.com/Ste5anSec/fastapi-mutation-demo/blob/4bf489ad973a771c4d015afad42352e106cf928e/README.md)
