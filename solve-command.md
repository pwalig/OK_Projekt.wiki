# Solve

program call with `solve` command:

`./knapsack-solver.exe`  `solve`  `[file path]` `[algorithm]` `[optional arguments]`

`[file path]` - full path to .json file containing problem

`[algorithm]` - algorithm with which to solve the problem.

Available algorithms:
- `greedy`
- `brute-force`
- `branch-and-bound`


## Optional Arguments:
- `-p` - prints solution on the command line
- `-o` `[file path]` - saves solution in file specified in `[file path]`

### Greedy - Optional arguments:
- `-sort` `[sort mode]`, where `[sort mode]` can be:
  - `value/weight`
  - `value`
  - `weight`
  - `random`
  - `dont-sort`

### Brute Force - Optional arguments:
- `-recursive`
- `-early`
- `-order` - forces specific order of looking through the possible solutions, can be one of the following:
  - `zero`
  - `one`
  - `unconstrained`
  - `gray-code`
  - `random`