# 0/1 Knapsack — Interactive DP Solver

A pure front-end page that solves the 0/1 Knapsack problem with dynamic programming and shows the
work: you enter the items and the capacity, the DP table fills cell by cell, and the page reports
which items are chosen and what the maximum value is. A second tab runs the same problem top-down
(memoization) and bottom-up (tabulation) and compares the measured time and the memory each one
uses. A third tab explains the problem, the state, the base cases, the recurrence and the complexity.

Live: https://mike-tlaat.github.io/dp-knapsack/

## Run it

Open `index.html` in any browser. There is no build step, no dependency and no server: it is one
HTML file with plain JavaScript. Opening the file directly from disk works.

## What is on the page

**Solver**

- Items with a weight and a value, and a capacity. Add, edit or remove items.
- Defaults are the worked example from the course section: capacity 5, Book (2 kg, 12),
  Laptop (3 kg, 20), Camera (4 kg, 25).
- Play / Step / Restart controls walk through the table one cell at a time. The current cell is
  highlighted, and so are the two cells the recurrence reads: the include branch
  `dp[i-1][w - weight]` and the exclude branch `dp[i-1][w]`.
- Each step prints the substitution with real numbers, for example
  `max(25 + dp[2][1] = 0, dp[2][5] = 32) = 32`.
- When the table is complete the page backtracks through it and lists the chosen items, their
  total weight and the maximum value.

**Compare**

- Top-down memoization and bottom-up tabulation are two separate functions over the same input.
- Both are timed with `performance.now()` after a warm-up, repeated and averaged, so the number is
  not a single noisy sample.
- States stored and memory are reported for both. Bottom-up is one 32-bit integer per cell, which
  is exact; top-down is one `Map` entry per reachable state, and the byte figure there is an
  estimate and is labelled as one.
- A stress test runs a fixed larger input (25 items, capacity 200, 5,226 cells) so the timing
  difference is meaningful instead of microseconds.

**Explain**

- The problem statement and the 0/1 constraint.
- State, base cases and the recurrence, written out.
- The worked example table from the section, reproduced.
- Time and space complexity, and why the problem has the two properties DP needs: overlapping
  subproblems and optimal substructure.
- The definitions of top-down memoization and bottom-up tabulation.

## Formulation

State: `dp[i][w]` = maximum value using the first `i` items with capacity at most `w`.

Base cases: `dp[0][w] = 0` and `dp[i][0] = 0`.

Transition:

```
if weight[i-1] <= w:
    dp[i][w] = max(
        value[i-1] + dp[i-1][w - weight[i-1]],
        dp[i-1][w]
    )
else:
    dp[i][w] = dp[i-1][w]
```

Answer: `dp[n][W]`, and the chosen items come from walking back from that cell: if
`dp[i][w] != dp[i-1][w]` then item `i` was taken.

Time `O(n * W)`, space `O(n * W)` for the full table (`O(W)` if only the previous row is kept).

## Layout

```
index.html   the whole application: markup, styles and script
README.md    this file
```

Built for the Dynamic Programming course project.
