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
- Options without integer arguments.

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
- Assisting with the mathematical complexity analysis of the Medium strategy.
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

Push and swap operations require constant CPU time. Rotate and reverse rotate operations require linear CPU time in the worst case because the implementation traverses the list to locate its last node or the node preceding it.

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

Operations that cannot modify a stack, such as rotating a stack containing only one element, do not generate unnecessary instructions.

Combined operations are counted as a single instruction when at least one of their component operations modifies a stack.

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

Explicitly selected Simple, Medium, and Complex strategies retain their respective sorting algorithms regardless of the input size or disorder level, except when the input is already sorted.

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

Elements are transferred to stack `b` from smallest to largest. Returning them to stack `a` therefore places the smallest element at the top and produces ascending order.

**Why this algorithm was selected:** It provides a straightforward baseline that is easy to understand and compare with the other strategies. Choosing the shorter rotation direction reduces unnecessary operations.

**Operation complexity:**

With `m` elements remaining, bringing the minimum to the top requires at most `floor(m / 2)` rotations.

The total number of rotations is bounded by the sum of these costs over all remaining stack sizes. Additionally, the algorithm performs `n` push operations to stack `b` and `n` push operations back to stack `a`.

Therefore, the total worst-case operation complexity is:

```text
O(n²)
```

**Space complexity:** The two stacks together require O(n) space. The sorting algorithm uses O(1) additional space for pointers and counters.

### Medium — Moving Index Range

The Medium strategy distributes elements using a moving range of indices and then returns them in descending index order.

The range size is:

```text
k = floor(sqrt(n))
```

A counter `i` tracks the number of elements already pushed to stack `b`.

For the top element of stack `a`:

1. If its index is at most `i`, perform `pb` followed by `rb`, placing it at the bottom of stack `b`. If stack `b` contains only one element, no rotation is necessary.
2. Otherwise, if its index is at most `i + k`, perform `pb`, leaving it at the top of stack `b`.
3. Otherwise, perform `ra` to examine another element.

After each push, `i` increases, advancing the accepted range.

The range size remains constant throughout distribution, but its upper boundary moves forward whenever an element is pushed.

Once stack `a` is empty, repeatedly locate the largest remaining index in stack `b`, bring it to the top using the shorter rotation direction (`rb` or `rrb`), and perform `pa`.

Returning elements from largest to smallest produces ascending order in stack `a`.

**Why this algorithm was selected:** Accepting a moving range of indices creates more opportunities to push elements than searching for one exact value. Placing relatively smaller indices at the bottom of stack `b` and larger indices at the top organizes the stack for more efficient maximum extraction.

**Operation complexity:**

Let `n` be the total number of elements and `k = floor(sqrt(n))` be the moving range size.

The algorithm consists of two phases.

#### Distribution — O(n² / k + n)

After `i` pushes, the accepted indices range from `0` to `min(i + k, n - 1)`.

When at least `k + 1` elements remain, there are at least `k + 1` eligible indices still in stack `a`, because at most `i` of the accepted indices have already been transferred to stack `b`.

The acceptance boundary never decreases. Therefore, a complete traversal of the remaining stack processes at least `k + 1` eligible elements, unless fewer elements remain.

At most O(n / k + 1) such traversals are required, each costing at most O(n) operations.

The distribution phase consequently requires:

```text
O(n² / k + n)
```

#### Reconstruction — O(nk)

During distribution, elements pushed without rotation are inserted at the top of stack `b`, while elements pushed with rotation are inserted at the bottom.

These rules create two groups:

- A top group in reverse insertion order.
- A bottom group in insertion order.

The newest ends of these groups meet at a circular boundary between the top and bottom of stack `b`.

Consider an element with index `m` inserted after `t` previous pushes.

For an element inserted into the top group, the acceptance condition is:

```text
t < m <= t + k
```

Any later element inserted into this group with an index smaller than `m` must also satisfy the condition that its index is greater than its insertion counter. Since `m <= t + k`, there can be at most `k` such later insertions.

For an element inserted into the bottom group, the acceptance condition is:

```text
m <= t
```

Every previously inserted index is at most `t + k - 1`. Consequently, among the `t` previously inserted elements, at most `t + k - m` can have indices greater than `m`.

At least `max(0, m - k)` smaller indices have therefore already been inserted, leaving at most `k` smaller indices available for later insertion.

During reconstruction, elements are removed in descending index order. When index `m` becomes the largest remaining index, all indices greater than `m` have already been removed.

Thus, in either group, at most O(k) remaining elements separate `m` from the circular boundary.

Removing a maximum preserves the circular order of the other elements. The new stack head remains adjacent to the removed element's position and therefore within O(k) distance of the boundary.

Since every subsequent maximum is also within O(k) distance of this boundary, each maximum can be reached using O(k) rotations.

There are `n` maximum extractions, each followed by one `pa` operation. The reconstruction phase consequently requires:

```text
O(nk + n)
```

#### Total Operation Complexity

Combining the distribution and reconstruction phases gives:

```text
O(n² / k + nk + n)
```

Since `k = floor(sqrt(n))`:

```text
O(n² / sqrt(n) + n * sqrt(n) + n)
```

The resulting worst-case operation upper bound is:

```text
O(n√n)
```

This complexity refers to the number of generated Push_swap operations, rather than the CPU execution time of the linked-list implementation.

**Space complexity:** The two stacks together require O(n) space. The algorithm reuses existing nodes and uses O(1) additional space for pointers and counters.

### Complex — Binary LSD Radix Sort

The Complex strategy sorts the assigned indices by processing their binary digits, starting with the least significant bit.

The number of required bits is determined by the largest index, which is `n - 1`.

For each bit position:

1. Examine each of the `n` elements in stack `a` once.
2. If the current bit of the top element's index is `0`, push it to stack `b` using `pb`.
3. If the bit is `1`, rotate stack `a` using `ra`.
4. After processing all elements, push every element from stack `b` back to stack `a` using `pa`.
5. Continue with the next bit.

The current bit is extracted using bitwise operators:

```c
(index >> i) & 1
```

The right-shift operator moves the selected bit to the least significant position, while the bitwise AND operator extracts its value.

This expression does not modify the stored index. The algorithm moves complete stack nodes according to their bit values.

Each pass groups indices according to the current bit while preserving their relative order within each group.

Elements with a bit value of `1` retain their relative order through rotation. Elements with a bit value of `0` have their order reversed when pushed to stack `b`, and reversed again when returned to stack `a`.

This stability preserves the ordering established by earlier bit passes.

For example:

```text
Initial indices:    3 0 2 1
Binary values:      11 00 10 01

After bit 0:        0 2 3 1
After bit 1:        0 1 2 3
```

After all relevant bits have been processed, stack `a` is sorted and stack `b` is empty.

**Why this algorithm was selected:** Binary radix sort provides a predictable operation bound. Using indices instead of the original values allows negative numbers and large integer values to be handled without special cases.

**Operation complexity:**

The largest index is `n - 1`, so O(log n) bit passes are required.

Each pass generates at most `n` distribution operations (`pb` or `ra`) and at most `n` return operations (`pa`).

Each pass therefore requires O(n) operations.

Combining the number of passes with the number of operations per pass gives:

```text
O(n) * O(log n) = O(n log n)
```

**Space complexity:** The stacks require O(n) space in total. The algorithm reuses existing nodes and uses O(1) additional space for pointers and counters.

### Adaptive — Size and Disorder-Based Selection

The Adaptive strategy is the default when no strategy selector is provided.

Already sorted inputs require no operations. Inputs containing two to five elements use the specialized small-stack sorting routines when sorting is necessary.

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
| n > 5, 0.20 <= disorder < 0.50 | Medium | O(n√n) |
| n > 5, disorder >= 0.50 | Complex | O(n log n) |

The conditions are evaluated in the order shown above.

The small-stack optimization takes priority over disorder-based selection in Adaptive mode.

For larger inputs, exactly 20% disorder selects Medium, and exactly 50% disorder selects Complex.

**Why this strategy was selected:** The disorder thresholds follow the complexity regimes specified by the subject.

- Low-disorder inputs use the straightforward minimum-extraction baseline.
- Medium-disorder inputs use the moving index range to reduce unnecessary rotations during extraction.
- High-disorder inputs use radix sort, whose operation bound does not depend on the initial arrangement of the elements.
- Small inputs benefit from specialized sorting routines with bounded operation counts.

This selection follows the required complexity regimes but does not guarantee the smallest operation count among all three algorithms for every individual input.

**Operation complexity:** Calculating disorder and selecting a strategy generate no Push_swap operations. Each branch therefore inherits the operation upper bound of its selected algorithm.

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

The initial disorder is measured before sorting operations are performed.

Each generated operation increments its corresponding counter and the total operation counter. Combined operations such as `ss`, `rr`, and `rrr` are counted as single instructions.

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

When a specialized small-stack sorting routine is selected, the `is_small_sort` field in the benchmark structure records this information.

The benchmark uses this field to report the small-stack strategy instead of determining the complexity class solely from the initial disorder.

For already sorted inputs, no sorting operations are performed. The benchmark reports the selected strategy class and a total operation count of zero.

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

### Adaptive Strategy Tests

Test the low-disorder regime:

```bash
./push_swap --bench --adaptive 1 2 3 4 6 5
```

Test the medium-disorder regime:

```bash
./push_swap --bench --adaptive 3 2 1 5 4 6
```

Test the high-disorder regime:

```bash
./push_swap --bench --adaptive 6 5 4 3 2 1
```

These inputs should select Simple, Medium, and Complex, respectively.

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

Verify that the total operation count matches the number of generated instructions:

```bash
ARG="4 67 3 87 23"
./push_swap --bench $ARG > operations.txt 2> bench.txt
wc -l < operations.txt
cat bench.txt
```

The number of lines in `operations.txt` should match the reported `total_ops`.

The sum of all individual operation counters should also equal `total_ops`.

### Error Handling Tests

```bash
./push_swap 1 2 2
./push_swap 1 abc 3
./push_swap 2147483648
./push_swap -2147483649
./push_swap ""
./push_swap "   "
./push_swap +
./push_swap -
./push_swap 42abc
./push_swap --unknown 3 2 1
./push_swap --simple --complex 3 2 1
./push_swap --bench --bench 3 2 1
./push_swap --bench
./push_swap --adaptive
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
./push_swap --simple 1 2 3 4 5
./push_swap --medium 1 2 3 4 5
./push_swap --complex 1 2 3 4 5
./push_swap --adaptive 1 2 3 4 5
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

### Medium Strategy Scaling Test

The following commands measure the generated operation counts of the Medium strategy for increasing input sizes:

```bash
for n in 100 200 500 1000 2000
do
    echo "Input size: $n"
    for i in $(seq 1 10)
    do
        ARG="$(shuf -i 1-100000 -n "$n")"
        ./push_swap --medium $ARG | wc -l
    done
done
```

These measurements help evaluate the practical growth of the operation count. They support performance analysis but do not replace the theoretical worst-case complexity argument.

### Memory Leak Testing

```bash
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./push_swap --bench 3 2 1
```

Test each sorting strategy:

```bash
ARG="8 3 7 1 6 2 5 4"

for strategy in simple medium complex adaptive
do
    valgrind --leak-check=full --show-leak-kinds=all \
        ./push_swap --"$strategy" $ARG
done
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
