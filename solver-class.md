# Solver Class

## Generic Scheme
```c++
using namespace knapsack_solver;

class [Name]Solver{
    public:
    [Name]Solver() = delete;

    struct Options{
        // fields
        Options() = default;
        explicit Options(std::vector<std::string> & args);
    };

    static PackagedSolution Solve(PackagedProblem & problem, const Options & options);
    static std::string GetAlgorithmName(const Options & options);
    static bool expect_perfection;
};
```

## Implemented Solvers
- [GreedySolver](https://github.com/pwalig/OK_Projekt/wiki/greedy-solver)