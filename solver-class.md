# Solver Class

## Generic Scheme
```c++
namespace knapsack_solver{

class Solver{
    public:
    Solver() = delete;

    struct Options{
        // fields
        Options() = default;
        explicit Options(std::vector<std::string> & args);
    };

    static PackagedSolution Solve(PackagedProblem & problem, const Options & options);
    static std::string GetAlgorithmName(const Options & options);
    static bool expect_perfection;
};

}
```

## Implemented Solvers
- [GreedySolver](https://github.com/pwalig/OK_Projekt/wiki/greedy-solver)
- [BruteForceSolver](https://github.com/pwalig/OK_Projekt/wiki/brute-force-solver)
- [BranchAndBoundSolver](https://github.com/pwalig/OK_Projekt/wiki/branch-and-bound-solver)
- [DynamicSolver](https://github.com/pwalig/OK_Projekt/wiki/dynamic-solver)
- [GreedyHeuristicSearchSolver](https://github.com/pwalig/OK_Projekt/wiki/greedy-heuristic-search-solver)
- [GRASPSolver](https://github.com/pwalig/OK_Projekt/wiki/grasp-solver)