# LeetCode Solutions in Java

[![LeetCode](https://img.shields.io/badge/LeetCode-Kaneki404-FFA116?logo=leetcode&logoColor=white)](https://leetcode.com/u/Kaneki404/)

[![LeetCode Stats](https://leetcode-stats-card.vercel.app/api?username=Kaneki404&theme=dark)](https://leetcode.com/u/Kaneki404/)

Solutions are written in Java and pushed automatically by the [LeetHub](https://github.com/arunbhardwaj/LeetHub-2.0) browser extension the moment a submission is accepted on LeetCode. Solved count, difficulty split and ranking come live from the LeetCode profile above, so nothing in this README needs updating as the repo grows.

## Repository layout

```
0141-linked-list-cycle/
├── 0141-linked-list-cycle.java
└── README.md
```

- One folder per problem, named by its LeetCode number and slug (e.g. problem 141 → `0141-linked-list-cycle/`).
- Each folder holds the accepted Java solution plus an auto-generated `README.md` with the problem statement and difficulty — both committed automatically by LeetHub, no manual setup per problem.
- `stats.json` at the root tracks solved counts and file hashes for LeetHub itself — not meant to be hand-edited.
- To find a problem fast, press `t` on GitHub and type its number or name.

## Patterns and when to reach for them

The recurring techniques behind the solutions, and the signal in a problem that points to each one.

| Pattern | Reach for it when | Core idea |
|---|---|---|
| Stack | Matching or nesting, "most recent unmatched" | Push openers or indices; resolve the top when a closer arrives |
| Running counter | Balance or depth checks, no need to remember positions | One integer replaces the stack when only the count matters |
| Low/high counters | Wildcards that can act as either bracket | Track the minimum and maximum possible open count; clamp the minimum at 0, fail if the maximum goes below 0 |
| Sliding window | Longest or shortest contiguous range under a constraint | Grow the right edge, shrink the left edge only when the constraint breaks; never restart |
| Backtracking | "All" subsets, permutations, combinations, valid arrangements | Choose, recurse, undo; prune a branch as soon as it cannot lead to a valid answer |
| Greedy | A local choice that provably never hurts the final answer | Decide once per step and never revisit; check with a small counter-example first |
| Hash set / map | Membership, frequency, "have I seen this" | Trade O(n) space for O(1) lookup |
| Two pointers | Sorted input, or searching from both ends toward the middle | Move one or both pointers based on a comparison, shrinking the search space each step |
| Binary search | Sorted/monotonic search space, "find the boundary" | Halve the range each step by checking the midpoint against the condition |

## Complexity convention

Time and space follow standard notation over input size `n`. Backtracking solutions are exponential by nature (subsets are O(2^n), permutations O(n!)), so their cost is defined by the output size.

<!---LeetCode Topics Start-->
# LeetCode Topics
## Linked List
|  |
| ------- |
| [0141-linked-list-cycle](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/0141-linked-list-cycle) |
| [0206-reverse-linked-list](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/0206-reverse-linked-list) |
## Recursion
|  |
| ------- |
| [0206-reverse-linked-list](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/0206-reverse-linked-list) |
## Hash Table
|  |
| ------- |
| [0141-linked-list-cycle](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/0141-linked-list-cycle) |
| [1796-second-largest-digit-in-a-string](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/1796-second-largest-digit-in-a-string) |
## Two Pointers
|  |
| ------- |
| [0141-linked-list-cycle](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/0141-linked-list-cycle) |
## Floyd's Cycle Finding Algorithm
|  |
| ------- |
| [0141-linked-list-cycle](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/0141-linked-list-cycle) |
## Binary Search
|  |
| ------- |
| [0278-first-bad-version](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/0278-first-bad-version) |
## Interactive
|  |
| ------- |
| [0278-first-bad-version](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/0278-first-bad-version) |
## String
|  |
| ------- |
| [1796-second-largest-digit-in-a-string](https://github.com/ASHIFx/Leetcode-JAVA-DSA-/tree/master/1796-second-largest-digit-in-a-string) |
<!---LeetCode Topics End-->
