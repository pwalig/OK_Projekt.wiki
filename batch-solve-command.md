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
- `greedy`
- `brute-force`
- `branch-and-bound`

Command will create subfolder with solutions as a subfolder in directory specified by `[directory path]`.

## Optional arguments

### Greedy - Optional arguments:
- `-single-run`
- `-sort` `[sort mode]`, where `[sort mode]` can be:
  - `value/weight` - (default)
  - `value`
  - `weight`
  - `random`
  - `dont-sort`

### Brute Force - Optional arguments:
- `-recursive`
- `-iterative` - (default)
- `-early` - checks item fit before DFS call
- `-late` - check item fit in DFS call - (default)
- `-order` - forces specific order of looking through the possible solutions, can be one of the following:
  - `zero-first`
  - `one-first`
  - `unconstrained` - (default)
  - `gray-code`
  - `random`

### Branch and Bound - Optional arguments:
- `-early` - checks item fit before DFS call
- `-late` - check item fit in DFS call - (default)
- `-bf` - bounding function
  - `dynamic`
  - `continous`
  - `none` - (default)

### Greedy Heuristic Search - Optional arguments:
- `-coverage` `[coverage]` - the percentage of valid moves to discover in each DFS call, has to be a in range (0.0, 1.0], if set to 0.0 or below, solver will output empty answer. If set above 1.0 solver will treat it as if it was set to 1.0.
- `-sort` `[sort mode]`, where `[sort mode]` can be:
  - `value/weight` - (default)
  - `value`
  - `weight`
  - `random`
  - `dont-sort`