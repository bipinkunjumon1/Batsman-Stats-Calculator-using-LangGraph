```markdown
# Batsman Stats Calculator using LangGraph

A Python-based calculator for batsman statistics in cricket, built using LangGraph. This project demonstrates how to structure a simple computational workflow as a stateful graph, transitioning from data input to calculations and summary.

## Project Overview

This project utilizes langgraph to create a directed graph that:

1. Initializes State: Accepts runs, balls, fours, and sixes.

2. Calculates Strike Rate (SR): Executes a node to compute the SR value.

3. Calculates Balls Per Boundary (BPB): Executes a node to compute the BPB value.

4. Calculates Boundary Percentage: Executes a node to compute the boundary percentage.

5. Generates Summary: Passes the state to a final node to create a summary string.

## Features

* State Management: Uses TypedDict to maintain a consistent state across nodes.

* Modular Logic: Separate nodes for each calculation and summary.

* Graph Visualization: Includes code to render the graph structure using Mermaid.

## Technical Stack

* Language: Python

* Orchestration: LangGraph

* Data Handling: typing.TypedDict

## Installation

1. Clone the repository:

   ```
   git clone https://github.com/your-username/batsman-langgraph.git
   cd batsman-langgraph
   ```

2. Install dependencies:

   ```
   pip install langgraph
   ```

## How It Works

### The State

The BatsmanState keeps track of the runs, balls, fours, sixes, SR, BPB, boundary percentage, and the final summary:

```python
class BatsmanState(TypedDict):
    runs: int
    balls: int
    fours: int
    sixes: int

    sr: float
    boundary_percentage: float
    bpb: float
    summary: str
```

### The Graph Logic

The workflow follows parallel paths from START to calculations, then converges to summary:

* START → calculate_sr → summary → END
* START → calculate_bpb → summary → END
* START → calculate_boundary_percenatge → summary → END

## Usage

Run the script to see the output for a sample input:

```python
initial_state = {
    'runs': 100,
    'balls': 50,
    'fours': 10,
    'sixes': 5
}
final_state = workflow.invoke(initial_state)
print(final_state)
# Output: {'runs': 100, 'balls': 50, 'fours': 10, 'sixes': 5, 'sr': 0.02, 'boundary_percentage': 1050, 'bpb': 3.3333333333333335, 'summary': '\n    strike_rate- 0.02\n\nballs per boundary- 3.3333333333333335\n\nboundary_percentage- 1050\n'}
```

## Visualization

The project includes a utility to display the graph structure:

```python
from IPython.display import Image
Image(workflow.get_graph().draw_mermaid_png())
```
```
