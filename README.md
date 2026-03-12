# Divide & Conquer Algorithm Visualizer

A single-page interactive tool for visualizing divide and conquer algorithms step by step. Built with vanilla HTML, CSS, and JavaScript — no frameworks or dependencies.

## Algorithms Implemented

### Sorting
- **Merge Sort** — Splits array into halves, recursively sorts, then merges. Includes a dedicated merge lane that shows Left/Right comparison and output in real time.
- **Quick Sort** — Partitions around the last element as pivot. Highlights pivot selection, comparisons, and swaps.

### Matrix Multiplication
- **Naive D&C Multiply** — Divides matrices into quadrants, performs 8 recursive multiplications. Visualizes cell-by-cell accumulation for A × B = C.
- **Strassen's Method** — Reduces to 7 multiplications (M1–M7) using algebraic identities. Shows which cells of A and B feed into each M computation.

### Searching
- **Min & Max** — Finds both min and max using tournament-style ⌈3n/2⌉ − 2 comparisons. Splits array in half and combines results.
- **Max Subarray** — Finds the contiguous subarray with maximum sum (CLRS-style). Checks left half, right half, and crossing subarray at each level.

### Computational Geometry
- **Closest Pair** — Sorts points by X, splits at median, then checks a 2δ strip for cross-boundary pairs. Scatter plot visualization with divide lines and distance labels.
- **Convex Hull (QuickHull)** — Finds leftmost/rightmost extremes, partitions points above/below the line, recursively finds farthest point to build hull edges.

## How It Works

The app has three main parts:

1. **Step Generation** — When you load data (via preset or custom input), the selected algorithm runs and records every meaningful step into an array. Each step captures the full state: array contents, highlights, phase (divide/conquer/combine), and a description message.

2. **Canvas Renderer** — A `<canvas>` element draws the current step. Each algorithm has its own renderer (bar charts for sorting, grid cells for matrices, scatter plots for geometry). The renderer reads the step object and draws accordingly.

3. **Playback Controls** — Play/Pause auto-advances through steps on a timer. Step/Back lets you move one at a time. Speed slider adjusts the timer delay (70ms to 900ms).

## Project Structure

Everything lives in a single HTML file:

```
divide-conquer-visualizer.html
├── <style>        — All CSS (layout, theming, animations)
├── <body>         — Header tabs, sidebar panel, canvas, controls
└── <script>
    ├── META       — Algorithm configs (complexity, presets, descriptions)
    ├── State      — Current algo, steps array, cursor position
    ├── Generators — genMerge(), genQuick(), genMatrix(), etc.
    ├── Renderers  — drawBars(), drawMergeBars(), drawMatrixViz(), etc.
    └── Playback   — tick(), stepFwd(), stepBack(), resetViz()
```

## Input Formats

| Algorithm | Input Format | Example |
|-----------|-------------|---------|
| Sorting / Min-Max / Subarray | Comma-separated numbers | `38, 27, 43, 3, 9, 82` |
| Matrix Multiply / Strassen | Semicolon-separated rows (two textareas) | A: `1,2;3,4` B: `5,6;7,8` |
| Closest Pair / Convex Hull | Semicolon-separated x,y pairs | `0.1,0.5; 0.3,0.8; 0.6,0.4` |

Each algorithm also has built-in presets for quick testing.

## Design Choices

- **Single file** — No build step, no dependencies. Open in any browser and it just works.
- **Canvas rendering** — Chose canvas over DOM elements for the visualization area since it handles dynamic drawing (bars, lines, arcs, dashed lines) more naturally than managing hundreds of DOM nodes.
- **Step-based architecture** — Pre-computing all steps before playback means you can scrub back and forth without re-running the algorithm. Trade-off is memory usage for large inputs, but the input caps (24 values, 20 points) keep it manageable.
- **Color system** — Red for divide operations, green for conquer/sorted, amber for combine/active, blue for final/metadata. Consistent across all algorithms.

## Complexity Reference

| Algorithm | Divide | Conquer | Combine | Total |
|-----------|--------|---------|---------|-------|
| Merge Sort | O(1) | 2T(n/2) | O(n) | O(n log n) |
| Quick Sort | O(n) | T(k)+T(n-k-1) | O(1) | O(n log n) avg |
| Matrix Multiply | O(1) | 8T(n/2) | O(n²) | O(n³) |
| Strassen | O(1) | 7T(n/2) | O(n²) | O(n^2.807) |
| Min & Max | O(1) | 2T(n/2) | O(1) | O(n) |
| Max Subarray | O(1) | 2T(n/2) | O(n) | O(n log n) |
| Closest Pair | O(1) | 2T(n/2) | O(n) | O(n log n) |
| Convex Hull | O(n) | 2T(n/2) | O(1) | O(n log n) |

## Running

Just open `divide-conquer-visualizer.html` in a browser. That's it.
