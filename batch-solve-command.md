# Batch Solve

## Functionality
Solves all knapsack problems located in `[directory path]` at once with specified `[algorithm]`.

## Call
program call with `batch-solve` command:

`./knapsack-solver.exe`  `batch-solve`  `[directory path]` `[algorithm]` `[optional arguments]`

## Arguments
`[directory path]` - full path to folder containing *batch-info.json* file and *problems/* subfolder with .json problem files.

`[algorithm]` - algorithm with which to solve the problems.

Available algorithms:
  - [`greedy`](https://github.com/pwalig/OK_Projekt/wiki/greedy-command)
  - [`grasp`](https://github.com/pwalig/OK_Projekt/wiki/grasp-command)
  - [`greedy-heuristic-search`](https://github.com/pwalig/OK_Projekt/wiki/greedy-heuristic-search-command)
  - [`brute-force`](https://github.com/pwalig/OK_Projekt/wiki/brute-force-command)
  - [`branch-and-bound`](https://github.com/pwalig/OK_Projekt/wiki/branch-and-bound-command)
  - [`dynamic`](https://github.com/pwalig/OK_Projekt/wiki/dynamic-command)

Command will create subfolder with solutions as a subfolder in directory specified by `[directory path]`.

## Optional arguments

for algorithm specific argumets see [algorithm specific command argumets](https://github.com/pwalig/OK_Projekt/wiki/algorithm-specific-command-arguments)