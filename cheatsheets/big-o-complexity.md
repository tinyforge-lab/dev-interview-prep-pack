# Big O Complexity — Complete Reference Card

## Complexity Hierarchy (fastest → slowest)

```
O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
```

**Rule of thumb for interviews:** For n = 10^6, anything worse than O(n log n) will likely TLE.

| Complexity | n=10 | n=100 | n=1000 | n=10^6 | Feasible? |
|------------|------|-------|--------|--------|-----------|
| O(1) | 1 | 1 | 1 | 1 | Always |
| O(log n) | 3 | 7 | 10 | 20 | Always |
| O(n) | 10 | 100 | 1000 | 10^6 | Yes |
| O(n log n) | 33 | 664 | 10000 | 2×10^7 | Yes |
| O(n²) | 100 | 10^4 | 10^6 | 10^12 | n ≤ 10^4 |
| O(2ⁿ) | 1024 | 10^30 | — | — | n ≤ 25 |
| O(n!) | 3.6M | — | — | — | n ≤ 12 |

---

## Data Structures — Time Complexity

### Arrays / Dynamic Arrays (Python list, JS Array)

| Operation | Average | Worst | Notes |
|-----------|---------|-------|-------|
| Access by index | O(1) | O(1) | Direct memory address |
| Search (unsorted) | O(n) | O(n) | Linear scan |
| Search (sorted) | O(log n) | O(log n) | Binary search |
| Insert at end (append) | O(1) amortized | O(n) | Amortized due to resizing |
| Insert at beginning | O(n) | O(n) | Shifts all elements |
| Insert at index | O(n) | O(n) | Shifts elements right |
| Delete at end (pop) | O(1) | O(1) | |
| Delete at beginning | O(n) | O(n) | Shifts all elements |
| Delete at index | O(n) | O(n) | Shifts elements left |

**Space:** O(n)

### Linked List (Singly)

| Operation | Average | Worst | Notes |
|-----------|---------|-------|-------|
| Access by index | O(n) | O(n) | Must traverse |
| Search | O(n) | O(n) | |
| Insert at head | O(1) | O(1) | Update head pointer |
| Insert at tail | O(n) | O(n) | O(1) if tail pointer maintained |
| Insert at index | O(n) | O(n) | |
| Delete at head | O(1) | O(1) | |
| Delete at tail | O(n) | O(n) | Must find previous node |
| Delete at index | O(n) | O(n) | |

**Space:** O(n). Doubly linked: same complexities, but delete-at-tail = O(1).

### Hash Map / Hash Table (Python dict, JS Map/object)

| Operation | Average | Worst | Notes |
|-----------|---------|-------|-------|
| Insert | O(1) | O(n) | Worst case: all keys collide |
| Lookup | O(1) | O(n) | |
| Delete | O(1) | O(n) | |
| Search (by value) | O(n) | O(n) | Must scan all values |

**Space:** O(n). Worst case triggers when hash function is poor or adversarial.

### Hash Set

| Operation | Average | Worst |
|-----------|---------|-------|
| Insert | O(1) | O(n) |
| Contains | O(1) | O(n) |
| Delete | O(1) | O(n) |

### Stack (using array/deque)

| Operation | Time | Notes |
|-----------|------|-------|
| Push | O(1) | |
| Pop | O(1) | |
| Peek/Top | O(1) | |
| Search | O(n) | |

### Queue (using deque/linked list)

| Operation | Time | Notes |
|-----------|------|-------|
| Enqueue | O(1) | |
| Dequeue | O(1) | Use collections.deque, NOT list.pop(0) |
| Peek | O(1) | |
| Search | O(n) | |

> **Warning:** `list.pop(0)` in Python is O(n). Always use `collections.deque` for queues.

### Binary Search Tree (BST) — Balanced vs Unbalanced

| Operation | Average (balanced) | Worst (unbalanced/skewed) |
|-----------|--------------------|--------------------------|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Min/Max | O(log n) | O(n) |
| In-order traversal | O(n) | O(n) |

**Space:** O(n) storage, O(h) recursion stack where h = height. Balanced: h = log n.

### AVL Tree / Red-Black Tree (Self-balancing BSTs)

| Operation | Time | Notes |
|-----------|------|-------|
| Search | O(log n) | Guaranteed — height = O(log n) |
| Insert | O(log n) | Includes rebalancing |
| Delete | O(log n) | Includes rebalancing |

AVL: Stricter balance (height diff ≤ 1). Better for read-heavy workloads.
Red-Black: Looser balance. Better for write-heavy workloads. Used in Linux kernel, Java TreeMap.

### Heap / Priority Queue

| Operation | Time | Notes |
|-----------|------|-------|
| Insert (heappush) | O(log n) | Bubble up |
| Extract min/max | O(log n) | Bubble down |
| Peek min/max | O(1) | Root element |
| Build heap from array | O(n) | Not O(n log n) — Floyd's algorithm |
| Heapify (single) | O(log n) | |
| Search | O(n) | Heap is not ordered for search |
| Delete arbitrary | O(log n) | After O(n) search |

**Space:** O(n). Python `heapq` is a min-heap. For max-heap: negate values.

### Trie (Prefix Tree)

| Operation | Time | Notes |
|-----------|------|-------|
| Insert | O(m) | m = length of word |
| Search | O(m) | |
| Prefix search | O(m) | |
| Delete | O(m) | |

**Space:** O(ALPHABET_SIZE × m × n) where n = number of words. Up to O(26 × avg_len × n).

### Graph

| Representation | Space | Edge lookup | Neighbor iteration |
|---------------|-------|-------------|-------------------|
| Adjacency Matrix | O(V²) | O(1) | O(V) |
| Adjacency List | O(V + E) | O(degree) | O(degree) |

| Algorithm | Time | Space | Notes |
|-----------|------|-------|-------|
| BFS | O(V + E) | O(V) | Queue |
| DFS | O(V + E) | O(V) | Stack/recursion |
| Dijkstra (min-heap) | O((V + E) log V) | O(V) | Non-negative weights |
| Bellman-Ford | O(VE) | O(V) | Handles negative weights |
| Floyd-Warshall | O(V³) | O(V²) | All-pairs shortest path |
| Topological Sort (Kahn's) | O(V + E) | O(V) | DAGs only |
| Prim's MST | O((V + E) log V) | O(V) | Min spanning tree |
| Kruskal's MST | O(E log E) | O(V) | Sort edges + Union-Find |
| Union-Find | O(α(n)) amortized | O(n) | Nearly O(1) with path compression |

---

## Sorting Algorithms — Quick Reference

| Algorithm | Best | Average | Worst | Space | Stable? |
|-----------|------|---------|-------|-------|---------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Counting Sort | O(n + k) | O(n + k) | O(n + k) | O(k) | Yes |
| Radix Sort | O(nk) | O(nk) | O(nk) | O(n + k) | Yes |
| Tim Sort | O(n) | O(n log n) | O(n log n) | O(n) | Yes |
| Bucket Sort | O(n + k) | O(n + k) | O(n²) | O(n) | Yes |

*Tim Sort is what Python and Java use internally.*

---

## Common Algorithm Patterns — Complexity

### Searching

| Algorithm | Time | Space | Requirement |
|-----------|------|-------|-------------|
| Linear Search | O(n) | O(1) | None |
| Binary Search | O(log n) | O(1) iterative / O(log n) recursive | Sorted array |
| Jump Search | O(√n) | O(1) | Sorted array |
| Interpolation Search | O(log log n) avg | O(1) | Sorted, uniform distribution |

### String Algorithms

| Algorithm | Time | Space | Use Case |
|-----------|------|-------|---------|
| Naive pattern match | O(nm) | O(1) | Simple cases |
| KMP | O(n + m) | O(m) | Pattern matching |
| Rabin-Karp | O(n + m) avg | O(1) | Multiple pattern search |
| Z-algorithm | O(n + m) | O(n + m) | Pattern matching |
| Manacher's | O(n) | O(n) | Longest palindromic substring |
| Longest Common Subsequence | O(nm) | O(nm) or O(min(n,m)) | DP |
| Edit Distance (Levenshtein) | O(nm) | O(nm) or O(m) | DP |

### Dynamic Programming

| Problem Type | Time | Space | Notes |
|-------------|------|-------|-------|
| Fibonacci (naive) | O(2ⁿ) | O(n) | Don't do this |
| Fibonacci (memoized) | O(n) | O(n) | |
| Fibonacci (tabulated) | O(n) | O(1) | Space optimized |
| 0/1 Knapsack | O(nW) | O(nW) | n items, W capacity |
| Longest Common Subsequence | O(nm) | O(nm) | |
| Longest Increasing Subsequence | O(n²) | O(n) | DP approach |
| LIS (patience sorting) | O(n log n) | O(n) | Binary search approach |
| Matrix Chain Multiplication | O(n³) | O(n²) | |
| Coin Change (min coins) | O(n × amount) | O(amount) | |
| Edit Distance | O(nm) | O(nm) | |

### Tree Traversals

| Traversal | Time | Space (balanced) | Space (skewed) |
|-----------|------|-----------------|----------------|
| In-order (recursive) | O(n) | O(log n) | O(n) |
| Pre-order (recursive) | O(n) | O(log n) | O(n) |
| Post-order (recursive) | O(n) | O(log n) | O(n) |
| Level-order (BFS) | O(n) | O(w) — max width | O(n) |
| Morris Traversal | O(n) | O(1) | O(1) |

---

## Space Complexity Notes

### Recursion Stack Space
- Each recursive call adds a frame to the call stack
- DFS on a tree of height h: O(h) space
- Balanced BST: O(log n) stack space
- Skewed BST / worst case: O(n) stack space
- BFS uses O(w) queue space where w = max width (can be O(n) at bottom level)

### In-Place vs Not
- In-place sorting: O(1) extra space (Bubble, Selection, Insertion, Heap Sort)
- Not in-place: Merge Sort O(n), Counting Sort O(k)
- Quick Sort: O(log n) average (recursion stack), O(n) worst

---

## Amortized Analysis

| Operation | Per-operation worst | Amortized | Example |
|-----------|--------------------|-----------|----|
| ArrayList append | O(n) resize | O(1) | Python list |
| HashMap insert | O(n) rehash | O(1) | Python dict |
| Stack push/pop | O(1) | O(1) | Straightforward |
| Union-Find operations | O(log n) | O(α(n)) ≈ O(1) | With path compression + rank |

---

## Master Theorem (Divide & Conquer Recurrences)

For `T(n) = aT(n/b) + f(n)`:

Let `c = log_b(a)`:
- If `f(n) = O(n^(c-ε))` → `T(n) = Θ(n^c)` *(recursion dominated)*
- If `f(n) = Θ(n^c)` → `T(n) = Θ(n^c log n)` *(equal work)*
- If `f(n) = Ω(n^(c+ε))` → `T(n) = Θ(f(n))` *(work at root dominated)*

**Common examples:**
| Recurrence | Result | Algorithm |
|-----------|--------|-----------|
| T(n) = 2T(n/2) + O(n) | O(n log n) | Merge Sort |
| T(n) = 2T(n/2) + O(1) | O(n) | Binary tree traversal |
| T(n) = T(n/2) + O(1) | O(log n) | Binary Search |
| T(n) = 4T(n/2) + O(n²) | O(n² log n) | Strassen-like |

---

## Quick Complexity Estimation for Interviews

When asked "what's the complexity?":

1. **Nested loops** → O(n²) per nesting level. Three nested = O(n³).
2. **Halving each iteration** → O(log n).
3. **Halving + linear work at each level** → O(n log n).
4. **Recursion on every subset** → O(2ⁿ).
5. **Recursion on every permutation** → O(n!).
6. **Two pointers / sliding window** → O(n).
7. **Building a heap from n elements** → O(n), NOT O(n log n).
8. **Extracting k elements from heap of n** → O(k log n).

---

*Last updated: 2026 | For engineers targeting FAANG and top-tier technical interviews*
