# AI Labs – Learning Log

## 2026-11-01 · Lab 2 – A* search

**Key ideas**
- Heap item = `(f, g, state, path)`. Sort by **f = g + h** (sorting by g alone = uniform-cost search, h ignored).
- Mark a state visited on **pop**, not on push — marking on push lets an expensive first route block a cheaper later one.
- Popped a state that's already visited → `continue` (it's a stale, more expensive duplicate).
- **Admissible** (dopuszczalna): h(s) ≤ h*(s), where h* is the true *remaining* cost to the goal — h is never compared to g.
- Admissibility guarantees an optimal plan, not an efficient search. A huge h dominates g → A* behaves like greedy best-first.
- Inventing heuristics: **relax the rules** (teleporting tiles → misplaced tiles; sliding through tiles → Manhattan distance).
- Proof pattern: "one move lowers h by at most 1, and h = 0 at the goal → at least h moves are needed → h ≤ h*."
- Better admissible heuristic = closer to h* without going over. Manhattan ≥ wrong row/col ≥ misplaced, for every state.

**Results (8-puzzle, optimal plan = 26 moves)**
| Heuristic | h(start) | States visited |
|---|---|---|
| Misplaced tiles | 8 | 85,274 |
| Wrong row + wrong col | 13 | 22,381 |
| Manhattan | 18 | 6,688 |

**Mistakes I made (watch for these)**
- Looped `for item in heap` instead of `heapq.heappop(heap)` — a heap is only ordered when you pop.
- Wrote `new_g = g + f` — must add the action's cost, not f (f contains an estimate).
- Thought one move changes Manhattan distance by "−1 +1" — only one numbered tile moves; the blank isn't counted.
- Goal position of tile v on a 3×3 board: row `v // 3`, col `v % 3`.
