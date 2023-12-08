# Solve

knapsack-solver.exe [file path] [algorithm] [optional arguments]

## Positional Arguments:
- [file path]
- [algorithm]

## Optional Arguments:
- -p - prints solution on the command line
- -o [file path] - saves solution in file specified in [file path]

## Available algorithms
- greedy
- brute-force
- branch-and-bound

### Greedy - Optional arguments:
- -sort [sort mode], where [sort mode] can be:
  - value/weight
  - value
  - weight
  - random
  - dont-sort

### Brute Force - Optional arguments:
- -recursive
- -early