# Greedy Solver
```c++
class knapsack_solver::GreedySolver
```
Implementation of greedy algorithm for knapsack problem.

Contents:
- Options
- Public Methods

## Options
```c++
struct knapsack_solver::GreedySolver::Options
```
### Fields
- Sort Mode
  - name: `sort_mode`
  - type: [`knapsack_solver::Problem::SortMode`](https://github.com/pwalig/OK_Projekt/wiki/problem-sort-mode)
  - function: determines in what order to try adding items to solution
  - possible values:
    - `knapsack_solver::Problem::SortMode::VALUE_WEIGHT_RATIO`
    - `knapsack_solver::Problem::SortMode::VALUE`
    - `knapsack_solver::Problem::SortMode::WEIGHT`
    - `knapsack_solver::Problem::SortMode::DONT_SORT`
    - `knapsack_solver::Problem::SortMode::RANDOM`
- Multi Run
  - name: `multi_run`
  - type: `bool`

## Public Methods
### GreedyUniversal
#### Declaration
```c++
static Solution GreedyUniversal(const PackagedProblem & problem, const Options & options);
```
#### Arguments
[`PackagedProblem`](https://github.com/pwalig/OK_Projekt/wiki/packaged-problem) `problem` - problem to solve.

`options` - an instance of `GreedySolver::Options` struct, determining how to solve the problem.