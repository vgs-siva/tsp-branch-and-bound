# Travelling Salesman Problem using Branch and Bound for Finding Optimal Path

An interactive, single-page visualizer for solving the **Travelling Salesman Problem** with
branch and bound. Random cities are dropped on a map; the app then searches for the shortest
possible round trip, live — showing every edge considered, every branch pruned by the lower
bound, and the optimal route as it's discovered.

## Why this problem

Visit every city exactly once and return to the start, at minimum total distance. Branch and
bound explores partial routes depth-first, but computes a cheap lower bound at every step — the
moment a partial route can't possibly beat the best complete tour found so far, that entire
branch is pruned without ever being fully explored.

```
bound(i)      = (min₁(i) + min₂(i)) / 2      // two cheapest edges leaving city i
initialBound  = ceil( Σ bound(i) )
newBound      = bound − (edgeFactor(i) + min₁(j)) / 2
if newBound + weight ≥ bestCost → prune branch
else                             → descend and keep exploring
```

## Features

- **Random city generation** — pick a city count (4–7) and regenerate the layout at will; the
  Euclidean distance matrix is shown as a reference table.
- **Animated route map** — an SVG map that visualizes the real branch-and-bound search: dashed
  lines for edges being considered, solid lines for accepted moves, a flash for pruned branches,
  and a thick highlighted line for the best complete tour found so far. Play / pause / step /
  speed controls, plus a live stat strip (nodes explored, pruned, best cost so far).
- **Live trace log** — every bound computed and every prune/descend decision, with the exact
  formula values.
- **Results** — final minimum tour cost, the optimal path in visiting order, full search
  statistics, and a note on what fraction of the search tree pruning actually skipped.
- Pure HTML/CSS/JavaScript, no build step, no dependencies.

## Tech stack

- HTML5, CSS3 (custom properties, SVG rendering)
- Vanilla JavaScript (no frameworks/libraries)
- Google Fonts (Sora, IBM Plex Mono, Inter)

## Getting started

No installation required.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

Then just open `index.html` in any modern browser — or double-click the file.

## How to use

1. Choose a number of cities (4–7), or click **Regenerate cities** for a new random layout.
2. Click **Solve with branch and bound**.
3. Watch the search unfold on the map with **Play**, or step through it manually.
4. Scroll down for the minimum tour cost, the optimal path, and search statistics.

## Complexity

| | |
|---|---|
| Worst case | O(N!) |
| Pruning    | Two-cheapest-edges lower bound at every branch |

> Note: city count is capped at 7 in the UI — the algorithm itself scales further, but beyond
> ~7 random cities the search tree gets large enough that the step-by-step animation stops being
> watchable.

## Project structure

```
.
├── index.html      # everything — markup, styles, and logic in one file
└── README.md
```

## License

This project is open source and available under the [MIT License](LICENSE).
