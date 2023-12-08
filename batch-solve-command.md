# Batch Solve

program call with `batch-solve` command:

`./knapsack-solver.exe`  `batch-solve`  `[file path]` `[algorithm]` `[optional arguments]`

`[file path]` - full path to folder containing *batch-info.json* file and *problems/* subfolder with .json problem files.

`[algorithm]` - algorithm with which to solve the problems.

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
  - `any`
  - `gray-code`
  - `random`

### Branch and Bound - Optional arguments:
- `-early` - checks item fit before DFS call, late by default
- `-bf` - bounding function
  - `dynamic`
  - `continous`
  - `none`