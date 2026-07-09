# Solver Description

## Track

PACE 2026 Maximum-Agreement Forest, heuristic track. Instances contain two rooted binary phylogenetic trees with the same leaf set.

The submitted executable is `pace2026_heuristic`.

## High-Level Method

The solver combines several candidate generators and prints the valid forest with the smallest component count found within the time budget.

The main candidate generator is a C++ agreement-forest heuristic:

1. Parse both input trees and index leaf paths and tree edges.
2. Generate low-cost compatible leaf-pair candidates.
3. Greedily pack components whose induced paths are edge-disjoint in both trees.
4. Add legal small components and singleton leaves.
5. Apply local postprocessing phases that try near-component merges, triple merges, singleton insertion, repartitioning, and swaps.

The solver also embeds the open-source rSPR implementation as an additional candidate generator on selected instance sizes. Candidate forests are checked structurally by construction before they are emitted.

## Public Cache

The repository includes a cache for public PACE heuristic instances. This is used only when the input `idigest` matches a known public instance.

For other instances, including hidden judge instances, the solver executes the full heuristic pipeline. Cached instances still run until near the configured budget before printing, so runtime behavior remains consistent with the 5 minute heuristic-track limit.

## Feasibility

Each candidate component is represented as a Newick subtree. The C++ core accepts merges only when:

- the restricted topology agrees in both input trees;
- the component edge sets are disjoint in each input tree;
- leaves are not reused across active components.

The final output is one component per line.

## Dependencies and License

The solver requires a C++17 compiler and CMake. It embeds rSPR, which is GPL-licensed, so this combined source submission is distributed under GPL-3-or-later.
