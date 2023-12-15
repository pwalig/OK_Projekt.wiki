## Welcome to the OK_Projekt wiki!

> [!NOTE]
> Wiki is under construction.

Project aims to be a solver for multiple Knapsack Problem variants.

## Usage

### Compilation
Code can be compiled with any C++ compiler that supports C++17 standard or newer,

Compilation command:

`g++ -std=c++17 -g code/*cpp -o knapsack-solver.exe`

### Running the program
Program should be run with parameters.

generic program call:

`./knapsack-solver.exe`  `[command]`  `[positional arguments]`  `[optional arguments]`

For specific list of commands and arguments see [commands](https://github.com/pwalig/OK_Projekt/wiki/commands) page.

## Supported Problems
- Multi dimentional knapsack problem, but items are given as a graph, where each vertex in the graph is an item to pack. The problem is to find either path, cycle or tree in this graph, that fits in the knapsack and has maximum value.
- [Knapsack Problem](https://en.wikipedia.org/wiki/Knapsack_problem)
- [Multi Dimentional Knapsack Problem](https://en.wikipedia.org/wiki/Knapsack_problem#Multi-dimensional_knapsack_problem)

## Using
- C++ language
- [nlohmann/json](https://github.com/nlohmann/json) JSON parser for Modern C++

## Requirements
- C++17 standard or more recent

## Links
- [pw20we home](https://pw20we.cs.put.poznan.pl/doku.php?id=start)
- [pw20we OK](https://pw20we.cs.put.poznan.pl/doku.php?id=ok:optymalizacja_kombinatoryczna)
- [project on pw20we](https://pw20we.cs.put.poznan.pl/doku.php?id=ok23:s155972:s155972)
- [GitHub on wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis)
