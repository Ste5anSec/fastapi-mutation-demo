# FastAPI Regression Benchmark — Case Study Demo

A public benchmark of how well a FastAPI security regression suite detects deliberate faults.

## Boundary graph

![Boundary graph with normal and negative scenario branches](docs/assets/boundary-matrix-graph.svg)

[Open the graph and scenario notes](GRAPH.md) · [SVG](docs/assets/boundary-matrix-graph.svg) · [Editable Canvas](docs/assets/boundary-matrix-graph.canvas)

Green = normal scenario. Pink = negative scenario. Dashed = planned. Colors indicate scenario type. Outcomes and their source are listed in the graph notes.

## What I checked

I ran the same ten regression tests on a baseline application and a version with five faults added deliberately.


## Result

Ten tests passed on the baseline. The same suite detected all five seeded faults in the modified app. The result covers those five faults in the test application.

[MatrixBound Case Study Demos](https://github.com/Ste5anSec/MatrixBound-demo)
