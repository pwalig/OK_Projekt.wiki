# Solve

## Functionality
Solves knapsack problem contained in `[file path]` .json file with specified `[algorithm]`.

## Call
program call with `solve` command:

`./knapsack-solver.exe`  `solve`  `[file path]` `[algorithm]` `[optional arguments]`

## Arguments
`[file path]` - full path to .json file containing problem

`[algorithm]` - algorithm with which to solve the problem.

Available algorithms:
- `greedy`
- `brute-force`
- `branch-and-bound`


## Optional Arguments:
- `-p` - prints solution on the command line
- `-o` `[file path]` - saves solution in file specified in `[file path]`
- `-structure` `[structure to find]` - allows to override the problems structure to find. If chosen structure is different than one set in the problem file, then file association is removed and optimum is reset. `[structure to find]` can be one of the following:
  - `path` - (default)
  - `cycle`
  - `tree`
  - `connected-graph`
  - `ignore-connections`
- `-weight-treatment` `[weight treatment]` - allows to override the problems weight treatment. If chosen treatment is different than one set in the problem file, then file association is removed and optimum is reset. `[weight treatment]` can be one of the following:
  - `respect-all` - (default)
  - `ignore-all`
  - `respect-first-only`
  - `set-all-to-1`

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