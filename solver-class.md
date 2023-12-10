# Solver Class

## Generic Declatation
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

    // Solver specific methods
    static Solution Algorithm(PackagedProblem & problem, const Options & options);

    static PackagedSolution Solve(PackagedProblem & problem, const Options & options);
    static std::string GetAlgorithmName(const Options & options);
    static bool expect_perfection;
};

}
```
`Algorithm` can have any name, can take any other configuration of arguments, there can be many of them, but names of other methods have to match.

## Solve method
`Solve` method should select apropriate `Algorithm` if has many of them and call it in following fashion:
```c++
PackagedSolution Solver::Solve(PackagedProblem & problem, const Options & options){
    PackagedSolution ps;
    
    // run with time measure
    std::chrono::steady_clock::time_point start, end;
    start = std::chrono::steady_clock::now();
    ps.solution = Algorithm(problem, options);
    end = std::chrono::steady_clock::now();
    const std::chrono::duration<double> elapsed_seconds{end - start};
    ps.solve_time = std::chrono::duration<double>(elapsed_seconds).count();

    return ps;
}
```

## Implemented Solvers
- [GreedySolver](https://github.com/pwalig/OK_Projekt/wiki/greedy-solver)
- [BruteForceSolver](https://github.com/pwalig/OK_Projekt/wiki/brute-force-solver)
- [BranchAndBoundSolver](https://github.com/pwalig/OK_Projekt/wiki/branch-and-bound-solver)
- [DynamicSolver](https://github.com/pwalig/OK_Projekt/wiki/dynamic-solver)
- [GreedyHeuristicSearchSolver](https://github.com/pwalig/OK_Projekt/wiki/greedy-heuristic-search-solver)
- [GRASPSolver](https://github.com/pwalig/OK_Projekt/wiki/grasp-solver)