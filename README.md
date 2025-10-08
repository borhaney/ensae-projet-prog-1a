# Grid Pair Selection Project

## Problem Description

This project addresses a problem of selecting pairs of cells in an $n \times m$ grid, where $n \geq 1$ and $m\geq 2$. Each cell in the grid has two attributes: a color and a value. The possible colors are:

- 0: white (`'w'`)
- 1: red (`'r'`)
- 2: blue (`'b'`)
- 3: green (`'g'`)
- 4: black (`'k'`)

The values are positive integers.

### Objective

The goal is to select pairs of adjacent cells (horizontally or vertically) while adhering to certain color constraints. The pairs should minimize a score calculated as follows:

- The sum of the absolute differences of the values of the cells in each pair.
- The sum of the values of the unpaired cells, excluding black cells.

### Constraints

- Black cells cannot be paired.
- White cells can be paired with any other color (except black).
- Blue cells can be paired with blue, red, or white cells.
- Red cells can be paired with blue, red, or white cells.
- Green cells can only be paired with green or white cells.

## Provided Code Description

### Code Structure

- **`Grid` Class**: Represents the grid with attributes for dimensions, colors, and values of the cells.
- **`Solver` Class**: Contains the logic to solve the problem by selecting optimal pairs.
- **`main.py`**: Main script to run the solver on grids defined in input files.

### Input Files

The input files `f"grid{i}.in"` define the grids. The format is as follows:

- The first line contains $n$ and $m$.
- The next $n$ lines contain the colors of the cells.
- Optionally, the next $n$ lines contain the values of the cells (otherwise, values are assumed to be 1).

### Example

For a 2x3 grid:

```
2 3
0 0 0
0 0 0
5 8 4
11 1 3
```

## Usage

1. **Install Dependencies**: Ensure you have Python and matplotlib installed.
2. **Run the Solver**: Use the `main.py` script to run the solver.

```bash
python "code/main.py"
```
