# 0/1 Knapsack Algorithm Using Dynamic Programming

## Aim

To find the maximum profit that can be obtained by selecting items using the 0/1 Knapsack algorithm with Dynamic Programming without exceeding the given knapsack capacity.

---

## Objective

- To understand the working of the 0/1 Knapsack algorithm.
- To learn how Dynamic Programming is used to solve the Knapsack problem.
- To maximize the total profit within the given capacity.
- To analyze the time and space complexity of the algorithm.

---

## Introduction

The 0/1 Knapsack Problem is a well-known optimization problem in computer science. It consists of a set of items, where each item has a weight and a profit. The objective is to select items such that the total weight does not exceed the capacity of the knapsack while maximizing the total profit.

In the 0/1 Knapsack problem, each item can either be selected completely or not selected at all. An item cannot be divided into fractions.

Dynamic Programming is used to solve this problem by breaking it into smaller subproblems and storing their results to avoid repeated calculations.

---

## Algorithm

1. Start.
2. Read the number of items.
3. Read the weights of all items.
4. Read the profits of all items.
5. Read the capacity of the knapsack.
6. Create a Dynamic Programming table `dp` of size `(n+1) × (W+1)`.
7. Initialize the first row and first column with 0.
8. For each item, check all possible capacities.
9. If the weight of the current item is less than or equal to the current capacity, choose the maximum of:
   - Including the current item.
   - Excluding the current item.
10. If the weight of the current item is greater than the current capacity, exclude the item.
11. Store the result in the DP table.
12. The last cell of the table contains the maximum profit.
13. Display the maximum profit.
14. Stop.

---

## Example

**Input**
Number of items: 4
Weights:
1 3 4 5
Profits:
1 4 5 7
Knapsack Capacity:
7
**Output**
Maximum Profit = 9
---

## Time Complexity

| Case         | Complexity |
| ------------ | ---------- |
| Best Case    | O(nW)      |
| Average Case | O(nW)      |
| Worst Case   | O(nW)      |

Where:

- `n` = Number of items
- `W` = Knapsack capacity

---

## Space Complexity
---

## Advantages

- Provides an optimal solution for the 0/1 Knapsack problem.
- Avoids repeated calculations using Dynamic Programming.
- Easy to understand and implement.
- Useful for optimization problems.
- Can handle different combinations of items.

---

## Disadvantages

- Requires more memory compared to the greedy approach.
- Time complexity increases when the number of items or capacity is large.
- Not suitable for very large capacity values.
- Each item can either be selected or rejected, so fractions of items are not allowed.

---

## Applications

- Resource allocation.
- Budget planning.
- Cargo loading.
- Investment selection.
- Project selection.
- Storage optimization.
- Capacity planning.

---

## Conclusion

The 0/1 Knapsack algorithm using Dynamic Programming is an efficient method for finding the maximum profit within a given capacity. It considers every possible combination of items and stores previously calculated results in a DP table. Unlike the greedy approach, Dynamic Programming guarantees an optimal solution for the 0/1 Knapsack problem.
