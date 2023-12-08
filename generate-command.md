# Generate

### Call
program call with `generate` command:

`./knapsack-solver.exe`  `generate`  `[directory path]`  `[optional arguments]`

### Arguments
`[directory path]` - full path to .json file containing problem

### Optional Arguments:
- `-batch` `[amount]` - use batch generate
- `-isize` `[instance size]`
- `-subk` `[sub knapsacks]`
- `-maxks` `[max knapsack size]`
- `-maxv` `[max item value]`
- `-maxw` `[max item weight]`
- `-cd` `[connection density]`
- `-structure` `[structure to find]`, where `[structure to find]` can be one of the following:
  - `path`
  - `cycle`
  - `tree`
  - `connected`
  - `ignore`
- `-` `[]`