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
#### Sort Mode
- name: `sort_mode`
- type: [`knapsack_solver::Problem::SortMode`](https://github.com/pwalig/OK_Projekt/wiki/problem-sort-mode)
- function: determines in what order to try adding items to solution
- possible values:
  - `VALUE_WEIGHT_RATIO` - (default)
  - `VALUE`
  - `WEIGHT`
  - `DONT_SORT`
  - `RANDOM`
#### Multi Run
for some structures it is possible to initially skip an item, but adding some other items can enable the skipped item to be feasible
- name: `multi_run`
- type: `bool`
- default value: `true`

## Public Methods
### GreedyUniversal
#### Declaration
```c++
static Solution GreedyUniversal(const PackagedProblem & problem, const Options & options);
```
#### Arguments
[`PackagedProblem`](https://github.com/pwalig/OK_Projekt/wiki/packaged-problem) `problem` - problem to solve.

`options` - an instance of `GreedySolver::Options` struct, determining how to solve the problem.