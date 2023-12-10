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
- [`greedy`](https://github.com/pwalig/OK_Projekt/wiki/batch-solve-command)
- `brute-force`
- `branch-and-bound`

Command will create subfolder with solutions as a subfolder in directory specified by `[directory path]`.

## Optional arguments

for algorithm specific argumets see [algorithm specific command argumets](https://github.com/pwalig/OK_Projekt/wiki/algorithm-specific-command-arguments)