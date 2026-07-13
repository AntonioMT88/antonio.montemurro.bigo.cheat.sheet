# Big O Cheat Sheet

Understanding **Big O notation** helps you analyze how algorithms scale as input size grows.  
It describes *time complexity* and *space complexity* in the worst-case scenario.

## Common Time Complexities

### O(1) — Constant
No loops. Execution time does not depend on input size.

### O(log n) — Logarithmic
Divide and conquer algorithms (e.g. binary search).

### O(n) — Linear
Single loop over n elements.

### O(n log n) — Linearithmic
Efficient sorting algorithms.

### O(n²) — Quadratic
Nested loops over the same dataset.

### O(2ⁿ) — Exponential
Recursive solutions exploring all subsets.

### O(n!) — Factorial
Permutation-based brute force algorithms.

## Quick Rules

- **Always consider worst case**
- Drop constants → `O(2n) → O(n)`
- Different inputs → `O(a + b)`
- Nested loops → `O(a × b)`
- Drop non-dominant terms → `O(n² + n) → O(n²)`

## What Affects Complexity?

Operations that contribute to time complexity:

- Arithmetic operations (`+ - * /`)
- Comparisons (`< > ===`)
- Loops (`for`, `while`)
- Function calls
- Sorting algorithms

## Sorting Algorithms

| Algorithm      | Best Case   | Worst Case  | Space    |
|----------------|-------------|-------------|----------|
| Insertion Sort | O(n)        | O(n²)       | O(1)     |
| Selection Sort | O(n²)       | O(n²)       | O(1)     |
| Bubble Sort    | O(n)        | O(n²)       | O(1)     |
| Mergesort      | O(n log n)  | O(n log n)  | O(n)     |
| Quicksort      | O(n log n)  | O(n²)       | O(log n) |
| Heapsort       | O(n log n)  | O(n log n)  | O(1)     |

## Data Structures Complexity

| Structure    | Access | Search    | Insert    | Delete    |
|--------------|--------|-----------|-----------|-----------|
| Array        | O(1)   | O(n)      | O(n)      | O(n)      |
| Stack        | O(n)   | O(n)      | O(1)      | O(1)      |
| Queue        | O(n)   | O(n)      | O(1)      | O(1)      |
| Linked List  | O(n)   | O(n)      | O(1)      | O(1)      |
| Hash Table   | -      | O(1) avg  | O(1) avg  | O(1) avg  |

## Space Complexity

- Variables
- Data structures
- Function call stack
- Allocations

> **Note:** Iterating through half a collection is still **O(n)**.
