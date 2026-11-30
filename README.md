*This project has been created as part of the 42 curriculum by masik, ebeka.*

# Push_swap

## Description

Push_swap is a sorting project written in C. Its goal is to sort unique integers in ascending order using two stacks, named `a` and `b`, and a limited set of operations while keeping the number of operations as low as possible.

Initially, stack `a` contains the input integers and stack `b` is empty. After sorting, stack `a` contains the integers in ascending order, with the smallest value at the top, and stack `b` is empty.

The program provides four sorting strategies:

- **Simple:** Repeatedly extracts the smallest remaining element.
- **Medium:** Sorts elements using a moving range of indices.
- **Complex:** Sorts indices using binary radix sort.
- **Adaptive:** Selects a sorting algorithm based on the input size and initial disorder.

For inputs containing two to five integers, the Adaptive strategy uses specialized sorting routines to reduce unnecessary operations.

An optional `--bench` mode reports the initial disorder, selected strategy, theoretical complexity class, total operation count, and individual operation counts.

## Instructions

### Requirements

- A C compiler available through `cc`.
- `make`.
- A Unix-like environment, such as Linux or Ubuntu through WSL.

The required `libft` library is included in the repository and compiled automatically by the Makefile.

### Compilation

Run the following command from the root of the repository:

```bash
make
```

This creates the `push_swap` executable using the compiler flags `-Wall -Wextra -Werror`.

| Command | Description |
| --- | --- |
| `make` | Compile the project |
| `make clean` | Remove object files |
| `make fclean` | Remove object files, the executable, and the compiled library |
| `make re` | Clean and rebuild the project |

### Execution

Run the program with a list of unique integers:

```bash
./push_swap 4 67 3 87 23
```

Integers can also be passed as a space-separated string:

```bash
./push_swap "4 67 3 87 23"
```

Select a sorting strategy explicitly:

```bash
./push_swap --simple 4 67 3 87 23
./push_swap --medium 4 67 3 87 23
./push_swap --complex 4 67 3 87 23
./push_swap --adaptive 4 67 3 87 23
```

If no strategy is specified, `--adaptive` is used.

Enable benchmark reporting with `--bench`:

```bash
./push_swap --bench --adaptive 4 67 3 87 23
```

Options must appear before the integers. The strategy selector and `--bench` can appear in either order.

Sorting operations are written to standard output, one per line. Benchmark information is written to standard error.

### Input Validation

The program accepts unique integers between `-2147483648` and `2147483647`.

Invalid inputs produce `Error` followed by a newline on standard error.

Examples of invalid inputs include:

- Duplicate integers.
- Non-integer arguments.
- Integers outside the valid range.
- Empty arguments.
- Invalid or repeated strategy selectors.
- Repeated benchmark flags.

Running the program without arguments produces no output. Already sorted inputs generate no sorting operations.

## Resources

- **42 Push_swap subject (version 1.2):** Project rules, required sorting strategies, disorder calculation, benchmark requirements, and evaluation criteria.
- [NIST Dictionary of Algorithms and Data Structures](https://xlinux.nist.gov/dads/): Reference material on algorithms, data structures, and complexity.
- [NIST — Radix Sort](https://xlinux.nist.gov/dads/HTML/radixsort.html): Explanation of radix sorting.
- [GNU Make Manual](https://www.gnu.org/software/make/manual/html_node/index.html): Documentation on Makefile rules, dependencies, and compilation.

### AI Usage

AI was used to assist with the following tasks:

- Reviewing argument parsing, sorting logic, memory cleanup, and benchmark reporting.
- Discussing function-length adjustments for Norm compliance.
- Preparing test commands for sorting strategies, invalid inputs, integer boundaries, and benchmark output.
- Reviewing small-stack sorting routines and their operation counts.
- Discussing algorithmic complexity and the distinction between CPU time and Push_swap operation complexity.
- Explaining how to use the provided checker and separate standard output from standard error.
- Clarifying subject requirements and assisting with the structure and wording of this README.

## Data Structure

The two stacks are implemented using singly linked lists.

Each node contains the original integer value, its assigned index, and a pointer to the next node.

```c
typedef struct s_stack
{
    int             index;
    int             value;
    struct s_stack  *next;
}   t_stack;
```

A linked list allows the program to transfer nodes between stacks and modify their ordering by changing pointer connections without allocating new nodes during sorting.

Push and swap operations require constant CPU time. Rotate and reverse rotate operations require linear CPU time because the implementation traverses the list to locate its last node or the node preceding it.

However, each generated Push_swap instruction counts as a single operation in the complexity model defined by the subject.

The two stacks together store `n` nodes and require O(n) memory.

## Stack Operations

| Operation | Description |
| --- | --- |
| `sa` | Swap the first two elements of stack a |
| `sb` | Swap the first two elements of stack b |
| `ss` | Perform sa and sb simultaneously |
| `pa` | Move the top element of stack b to stack a |
| `pb` | Move the top element of stack a to stack b |
| `ra` | Move the first element of stack a to the bottom |
| `rb` | Move the first element of stack b to the bottom |
| `rr` | Perform ra and rb simultaneously |
| `rra` | Move the last element of stack a to the top |
| `rrb` | Move the last element of stack b to the top |
| `rrr` | Perform rra and rrb simultaneously |

## Algorithms

Before sorting, each value receives an index from `0` to `n - 1`, representing its position in ascending order.

Sorting these indices preserves the ordering of the original values and allows negative and positive integers to be handled in the same way.

For example:

| Value | Assigned index |
| --- | --- |
| 100 | 2 |
| -20 | 0 |
| 500 | 3 |
| 42 | 1 |

Index assignment is performed by counting how many values are smaller than each element.

This preprocessing step requires O(n²) CPU time but generates no Push_swap operations.

Explicitly selected Simple, Medium, and Complex strategies retain their respective sorting algorithms regardless of the input size or disorder level.

The Adaptive strategy uses specialized routines for inputs containing two to five integers. For larger inputs, it selects an algorithm based on the initial disorder.

Already sorted inputs generate no sorting operations.

The operation complexity of each strategy is evaluated using the number of generated Push_swap instructions, as required by the subject.

### Small Stack Sorting

The Adaptive strategy uses specialized sorting routines for inputs containing two to five integers.

#### Two Elements

If the first element is greater than the second, perform `sa`.

Otherwise, no operation is required.

#### Three Elements

1. Identify the largest element.
2. Move it to the bottom using `ra` or `rra`, if necessary.
3. Perform `sa` if the first two elements are not in ascending order.

#### Four or Five Elements

1. Locate the smallest remaining index.
2. Bring it to the top using the shorter rotation direction.
3. Push it to stack `b` using `pb`.
4. Repeat until three elements remain in stack `a`.
5. Sort the remaining three elements.
6. Return all elements from stack `b` using `pa`.

The removed elements are returned in reverse extraction order, producing an ascending stack `a`.

**Maximum operation counts:**

| Input size | Maximum operations |
| --- | --- |
| 2 | 1 |
| 3 | 2 |
| 4 | 6 |
| 5 | 10 |

**Why this algorithm was selected:** Specialized sorting routines reduce unnecessary operations for small inputs compared with general-purpose sorting strategies.

**Operation complexity:** O(1), because the routine is restricted to a maximum of five elements and therefore generates a bounded number of Push_swap operations.

**Space complexity:** O(1) additional space. The algorithm reuses existing stack nodes and requires only a fixed number of local variables.

This optimization is used exclusively by the Adaptive strategy.

### Simple — Minimum Extraction

The Simple strategy uses a selection-sort approach:

1. Find the smallest remaining index in stack `a`.
2. Bring it to the top using `ra` or `rra`, choosing the direction requiring fewer rotations.
3. Push it to stack `b` using `pb`.
4. Repeat until stack `a` is empty.
5. Push all elements back to stack `a` using `pa`.

Elements are transferred to stack `b` from smallest to largest. Returning them to stack `a` places the smallest element at the top and produces ascending order.

**Why this algorithm was selected:** It provides a straightforward baseline that is easy to understand and compare with the other strategies. Choosing the shorter rotation direction reduces unnecessary operations.

**Operation complexity:**

With `m` elements remaining, bringing the minimum to the top requires at most `floor(m / 2)` rotations.

Summing this cost over all elements, together with the pushes between stacks, gives an O(n²) upper bound.

**Space complexity:** The two stacks together require O(n) space. The sorting algorithm uses O(1) additional space for pointers and counters.

### Medium — Moving Index Range

The Medium strategy distributes elements using a moving range of indices and then returns them in descending index order.

The range size is:

```text
k = floor(sqrt(n))
```

A counter `i` tracks the number of elements already pushed to stack `b`.

For the top element of stack `a`:

1. If its index is at most `i`, perform `pb` followed by `rb`, placing it at the bottom of stack `b`.
2. Otherwise, if its index is at most `i + k`, perform `pb`, leaving it at the top of stack `b`.
3. Otherwise, perform `ra` to examine another element.

After each push, `i` increases, advancing the accepted range.

Once stack `a` is empty, repeatedly locate the largest remaining index in stack `b`, bring it to the top using the shorter rotation direction (`rb` or `rrb`), and perform `pa`.

Returning elements from largest to smallest produces ascending order in stack `a`.

**Why this algorithm was selected:** Accepting a range of indices creates more opportunities to push elements than searching for one exact value. Placing lower indices at the bottom of stack `b` and higher indices at the top is intended to reduce rotations during reconstruction.

**Operation complexity:**

The target complexity is O(n√n) Push_swap operations.

The algorithm consists of two phases:

- **Distribution — O(n² / k + n):** After `i` pushes, at least `k + 1` of the remaining indices are within the accepted range, unless fewer elements remain. A complete traversal of stack `a` therefore removes at least `k + 1` elements. There are O(n / k + 1) such traversals, each costing at most O(n) operations.
- **Reconstruction — intended O(nk):** The moving range and placement rules organize stack `b` to reduce the distance to the next maximum index. An O(nk) reconstruction bound requires demonstrating that consecutive maximum extractions need at most O(k) rotations.

Under this reconstruction bound, combining both phases gives:

```text
O(n² / k + nk + n)
```

With `k = floor(sqrt(n))`, this becomes:

```text
O(n√n)
```

The reconstruction bound must be justified for all valid inputs to establish the required worst-case operation complexity. Benchmark results alone do not constitute a mathematical proof.

**Space complexity:** The two stacks together require O(n) space. The algorithm reuses existing nodes and uses O(1) additional space for pointers and counters.

### Complex — Binary LSD Radix Sort

The Complex strategy sorts the assigned indices by processing their binary digits, starting with the least significant bit.

For each bit position:

1. Examine each of the `n` elements in stack `a` once.
2. If the current bit of the top element's index is `0`, push it to stack `b` using `pb`.
3. If the bit is `1`, rotate stack `a` using `ra`.
4. After processing all elements, push every element from stack `b` back to stack `a` using `pa`.

Each pass groups indices according to the current bit while preserving their relative order within each group. This preserves the ordering established by earlier passes.

After all relevant bits have been processed, stack `a` is sorted and stack `b` is empty.

**Why this algorithm was selected:** Binary radix sort provides a predictable operation bound. Using indices instead of the original values allows negative numbers and large integer values to be handled without special cases.

**Operation complexity:**

The largest index is `n - 1`, so O(log n) bit passes are required.

Each pass generates at most `n` distribution operations (`pb` or `ra`) and at most `n` return operations (`pa`).

Therefore, the total operation count is:

```text
O(n log n)
```

**Space complexity:** The stacks require O(n) space in total. The algorithm reuses existing nodes and uses O(1) additional space for pointers and counters.

### Adaptive — Size and Disorder-Based Selection

The Adaptive strategy is the default when no strategy selector is provided.

Already sorted inputs require no operations. Inputs containing two to five elements use the specialized small-stack sorting routines.

For larger inputs, Adaptive selects one of the three sorting algorithms based on the initial disorder of stack `a`.

#### Disorder Calculation

Disorder measures how far the initial stack is from being sorted.

It is calculated by counting inversions. An inversion is a pair of elements where the larger value appears before the smaller value.

For `n >= 2`:

```text
disorder = inversions / (n × (n - 1) / 2)
```

For fewer than two elements, disorder is `0`.

A disorder of `0` represents an already sorted input, while a disorder of `1` represents a reverse-sorted input.

For example, the input `3 1 2` contains two inversions out of three possible pairs.

```text
disorder = 2 / 3
disorder = 66.67%
```

#### Strategy Selection

| Condition | Selected algorithm | Operation complexity |
| --- | --- | --- |
| Already sorted | No operations | O(1) upper bound |
| 2 <= n <= 5 | Small Stack Sort | O(1) |
| n > 5, disorder < 0.20 | Simple | O(n²) |
| n > 5, 0.20 <= disorder < 0.50 | Medium | O(n√n) target |
| n > 5, disorder >= 0.50 | Complex | O(n log n) |

The small-stack optimization takes priority over disorder-based selection in Adaptive mode.

For larger inputs, exactly 20% disorder selects Medium, and exactly 50% disorder selects Complex.

**Why this strategy was selected:** The disorder thresholds follow the complexity regimes specified by the subject. Small inputs benefit from specialized routines, while larger inputs are handled using the Simple, Medium, or Complex strategy according to their initial disorder.

This selection does not guarantee the smallest operation count among all three algorithms for every individual input.

**Operation complexity:** Calculating disorder and selecting a strategy generate no Push_swap operations. Each branch inherits the operation bound of its selected algorithm.

The pairwise disorder calculation takes O(n²) CPU time, which is separate from the generated-operation complexity used by the subject.

**Space complexity:** The stacks require O(n) space in total. Disorder calculation and strategy selection use O(1) additional space.

## Benchmark Mode

The `--bench` flag enables benchmark reporting after sorting.

The benchmark includes:

- Initial disorder percentage with two decimal places.
- Selected strategy and theoretical complexity class.
- Total number of generated operations.
- Individual counts for all eleven Push_swap operations.

All benchmark information is written to standard error. Sorting instructions remain on standard output.

### Strategy Reporting

For inputs requiring sorting, the benchmark strategy labels are:

| Strategy | Benchmark label |
| --- | --- |
| Simple | Simple / O(n^2) |
| Medium | Medium / O(n sqrt(n)) |
| Complex | Complex / O(n log n) |
| Adaptive — Small input | Adaptive / Small Sort / O(1) |
| Adaptive — Low disorder | Adaptive / O(n^2) |
| Adaptive — Medium disorder | Adaptive / O(n sqrt(n)) |
| Adaptive — High disorder | Adaptive / O(n log n) |

### Small Stack Benchmark Example

```bash
./push_swap --bench 3 2 1
```

Expected output:

```text
ra
sa
[bench] disorder:    100.00%
[bench] strategy:    Adaptive / Small Sort / O(1)
[bench] total_ops:   2
[bench] sa:  1    sb:  0    ss:  0    pa:  0    pb:  0
[bench] ra:  1    rb:  0    rr:  0
[bench] rra: 0    rrb: 0    rrr: 0
```

The exact whitespace may vary according to terminal tab settings.

To display only benchmark information:

```bash
./push_swap --bench 3 2 1 > /dev/null
```

To save benchmark information separately:

```bash
./push_swap --bench 3 2 1 2> bench.txt
```

## Contributions

The project was developed collaboratively by `masik` and `ebeka` using Visual Studio Code Live Share.

Both learners worked together on the implementation and review of argument parsing, stack operations, index assignment, disorder calculation, sorting strategies, small-stack optimization, and benchmark reporting.

| Learner | Contributions |
| --- | --- |
| `masik` | Participated in collaborative coding sessions, discussed implementation choices, and reviewed the code together with `ebeka`. |
| `ebeka` | Participated in collaborative coding sessions, discussed implementation choices, and reviewed the code together with `masik`. |

Work was shared through pair programming rather than divided into separately owned files.

Both learners contributed throughout the project and share responsibility for understanding and explaining the complete implementation.

## Testing

Use the Linux checker provided with the subject to verify the generated operations.

Place `checker_linux` in the project directory and give it execution permission:

```bash
chmod +x checker_linux
```

Pass the same input values to both programs:

```bash
ARG="4 67 3 87 23"
./push_swap $ARG | ./checker_linux $ARG
```

The expected result is `OK`, indicating that stack `a` is sorted and stack `b` is empty.

### Test All Strategies

```bash
ARG="8 3 7 1 6 2 5 4"

for strategy in simple medium complex adaptive; do
    echo "$strategy"
    ./push_swap --"$strategy" $ARG | ./checker_linux $ARG
done
```

### Small Stack Tests

```bash
./push_swap 2 1
./push_swap 3 2 1
./push_swap 4 3 2 1
./push_swap 5 4 3 2 1
```

Verify correctness using the checker:

```bash
./push_swap 3 2 1 | ./checker_linux 3 2 1
./push_swap 5 4 3 2 1 | ./checker_linux 5 4 3 2 1
```

Verify operation counts:

```bash
./push_swap 3 2 1 | wc -l
./push_swap 5 4 3 2 1 | wc -l
```

For complete small-stack validation, test all possible permutations of inputs containing two to five distinct integers.

### Benchmark Reporting Tests

```bash
./push_swap --bench 3 2 1
./push_swap --bench --adaptive 3 2 1
./push_swap --bench --simple 3 2 1
./push_swap --bench --medium 3 2 1
./push_swap --bench --complex 3 2 1
```

Separate benchmark information from sorting operations:

```bash
ARG="4 67 3 87 23"
./push_swap --bench --adaptive $ARG 2> bench.txt | ./checker_linux $ARG
cat bench.txt
```

Only sorting operations are passed to the checker. Benchmark information is saved separately in `bench.txt`.

### Error Handling Tests

```bash
./push_swap 1 2 2
./push_swap 1 abc 3
./push_swap 2147483648
./push_swap -2147483649
./push_swap ""
./push_swap --unknown 3 2 1
./push_swap --simple --complex 3 2 1
./push_swap --bench --bench 3 2 1
```

Each command should produce `Error` followed by a newline on standard error.

### Integer Boundary Tests

```bash
./push_swap 2147483647 -2147483648 0
./push_swap +42 -42 0
```

### Already Sorted Inputs

```bash
./push_swap
./push_swap 42
./push_swap 1 2 3 4 5
```

These commands should generate no sorting operations.

### Random Inputs and Operation Counts

For 100 distinct integers:

```bash
ARG="$(shuf -i 1-10000 -n 100 | tr '\n' ' ')"
./push_swap $ARG | ./checker_linux $ARG
./push_swap $ARG | wc -l
```

For 500 distinct integers:

```bash
ARG="$(shuf -i 1-10000 -n 500 | tr '\n' ' ')"
./push_swap $ARG | ./checker_linux $ARG
./push_swap $ARG | wc -l
```

The version 1.2 subject specifies the following operation-count thresholds:

| Input size | Minimum pass | Good | Excellent |
| --- | --- | --- | --- |
| 100 integers | < 2000 | < 1500 | < 700 |
| 500 integers | < 12000 | < 8000 | < 5500 |

These values are evaluation targets, not measured results. Repeat the tests with different inputs to assess correctness and performance.

### Memory Leak Testing

```bash
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./push_swap --bench 3 2 1
```

Test invalid inputs to verify memory cleanup on error:

```bash
valgrind --leak-check=full --show-leak-kinds=all ./push_swap 3 2 1 2
```

### Norm Check

```bash
norminette
```

### Makefile Relink Test

```bash
make re
make
make
```

Repeated `make` commands should not perform unnecessary compilation or relinking when the source files have not changed.