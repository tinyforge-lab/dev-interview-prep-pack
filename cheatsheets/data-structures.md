# Data Structures — Operations, Tradeoffs, When to Use

---

## Arrays

### What It Is
Contiguous block of memory. Fixed-size in most low-level languages; dynamic (amortized O(1) append) in Python/JS.

### Core Operations
```python
arr = [1, 2, 3, 4, 5]

arr[2]          # O(1) access
arr.append(6)   # O(1) amortized
arr.insert(0, 0)  # O(n) — shifts everything right
arr.pop()       # O(1)
arr.pop(0)      # O(n) — shifts everything left — use deque instead!
arr.remove(3)   # O(n) — scan + shift
3 in arr        # O(n) — linear search

arr.sort()           # O(n log n) in-place, Timsort
sorted(arr)          # O(n log n), returns new list
arr[::-1]            # O(n) reverse
arr[1:4]             # O(k) slice where k = slice length
```

```javascript
const arr = [1, 2, 3, 4, 5];

arr[2];               // O(1)
arr.push(6);          // O(1) amortized
arr.unshift(0);       // O(n) — avoid for large arrays
arr.pop();            // O(1)
arr.shift();          // O(n) — use differently structured data
arr.splice(2, 1);     // O(n)
arr.includes(3);      // O(n)
arr.indexOf(3);       // O(n)

arr.sort((a, b) => a - b);  // O(n log n)
arr.slice(1, 4);             // O(k)
[...arr].reverse();          // O(n)
```

### Tradeoffs
| Pros | Cons |
|------|------|
| O(1) random access | O(n) insert/delete (except end) |
| Cache-friendly (contiguous memory) | Fixed size (low-level) or resize cost (high-level) |
| Simple index-based algorithms | Not great for frequent middle insertions |
| Space-efficient | |

### When to Use
- Default choice when you need index-based access
- Frequency tables / counting (`arr[char] += 1`)
- Sliding window problems
- Two-pointer problems
- When order matters and you need positional access
- Matrix/grid problems (2D array)

### Common Tricks
```python
# Prefix sum array — O(n) build, O(1) range sum queries
prefix = [0] * (len(arr) + 1)
for i, v in enumerate(arr):
    prefix[i+1] = prefix[i] + v
# Range sum [l, r] inclusive:
total = prefix[r+1] - prefix[l]

# Kadane's algorithm — max subarray sum
max_sum = cur = arr[0]
for x in arr[1:]:
    cur = max(x, cur + x)
    max_sum = max(max_sum, cur)
```

---

## Linked Lists

### Singly Linked List Implementation
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

# Common pattern: dummy head node
dummy = ListNode(0)
dummy.next = head

# Traverse
cur = head
while cur:
    print(cur.val)
    cur = cur.next

# Reverse in-place — O(n) time, O(1) space
def reverse(head):
    prev, cur = None, head
    while cur:
        nxt = cur.next
        cur.next = prev
        prev = cur
        cur = nxt
    return prev

# Find middle (slow/fast pointers)
def find_middle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow  # For even length, returns second middle

# Detect cycle
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

### Core Operations
| Operation | Singly | Doubly | With Tail Pointer |
|-----------|--------|--------|-------------------|
| Insert head | O(1) | O(1) | O(1) |
| Insert tail | O(n) | O(n) | O(1) |
| Delete head | O(1) | O(1) | O(1) |
| Delete tail | O(n) | O(1) | O(1) singly if you update |
| Delete node (given node) | O(n) to find prev | O(1) | — |
| Search | O(n) | O(n) | O(n) |

### Tradeoffs
| Pros | Cons |
|------|------|
| O(1) insert/delete at head | O(n) random access |
| Dynamic size, no reallocation | No cache locality |
| Efficient front operations | Extra memory per node (pointer) |
| Easy to merge/split | Not suitable for binary search |

### When to Use
- Implementing stacks and queues efficiently
- LRU Cache (doubly linked + hash map)
- When you need fast insertions/deletions at arbitrary positions (given the node)
- When you don't need random access

### Classic Patterns
```python
# Merge two sorted lists
def merge(l1, l2):
    dummy = cur = ListNode(0)
    while l1 and l2:
        if l1.val <= l2.val:
            cur.next = l1; l1 = l1.next
        else:
            cur.next = l2; l2 = l2.next
        cur = cur.next
    cur.next = l1 or l2
    return dummy.next

# Remove nth from end — one pass
def remove_nth(head, n):
    dummy = ListNode(0, head)
    fast = slow = dummy
    for _ in range(n + 1):
        fast = fast.next
    while fast:
        fast = fast.next
        slow = slow.next
    slow.next = slow.next.next
    return dummy.next
```

---

## Trees

### Binary Tree Node
```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

### Traversals
```python
# Recursive (DFS)
def inorder(root):    # Left → Root → Right  (BST: gives sorted order)
    if not root: return []
    return inorder(root.left) + [root.val] + inorder(root.right)

def preorder(root):   # Root → Left → Right  (good for copying/serialization)
    if not root: return []
    return [root.val] + preorder(root.left) + preorder(root.right)

def postorder(root):  # Left → Right → Root  (good for deletion, eval expressions)
    if not root: return []
    return postorder(root.left) + postorder(root.right) + [root.val]

# Iterative inorder (avoids recursion stack overflow)
def inorder_iter(root):
    result, stack, cur = [], [], root
    while cur or stack:
        while cur:
            stack.append(cur)
            cur = cur.left
        cur = stack.pop()
        result.append(cur.val)
        cur = cur.right
    return result

# Level-order BFS
from collections import deque
def level_order(root):
    if not root: return []
    result, queue = [], deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result
```

### Binary Search Tree (BST)
```python
# BST property: left.val < node.val < right.val (all subtrees)

def search(root, val):
    if not root or root.val == val:
        return root
    if val < root.val:
        return search(root.left, val)
    return search(root.right, val)

def insert(root, val):
    if not root:
        return TreeNode(val)
    if val < root.val:
        root.left = insert(root.left, val)
    elif val > root.val:
        root.right = insert(root.right, val)
    return root

# Validate BST
def is_valid_bst(root, lo=float('-inf'), hi=float('inf')):
    if not root: return True
    if not (lo < root.val < hi): return False
    return (is_valid_bst(root.left, lo, root.val) and
            is_valid_bst(root.right, root.val, hi))
```

### Key Tree Metrics
```python
def height(root):  # O(n)
    if not root: return 0
    return 1 + max(height(root.left), height(root.right))

def diameter(root):  # Longest path between any two nodes
    res = [0]
    def dfs(node):
        if not node: return 0
        l, r = dfs(node.left), dfs(node.right)
        res[0] = max(res[0], l + r)
        return 1 + max(l, r)
    dfs(root)
    return res[0]

def lowest_common_ancestor(root, p, q):
    if not root or root == p or root == q: return root
    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)
    return root if left and right else left or right
```

### When to Use What Tree
| Tree Type | Use When |
|-----------|----------|
| BST | Ordered data, range queries, O(log n) ops (if balanced) |
| AVL | Read-heavy, need strict balance guarantees |
| Red-Black | Write-heavy, used in OS/language internals |
| Heap | Need to repeatedly get min/max |
| Trie | String prefix search, autocomplete, word dictionary |
| Segment Tree | Range queries + range updates |
| Fenwick/BIT | Range sum queries, point updates (simpler than segment tree) |

---

## Graphs

### Representations
```python
# Adjacency list (most common for interview problems)
graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 3],
    3: [1, 2]
}

# From edge list
from collections import defaultdict
def build_graph(n, edges):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)  # omit for directed graph
    return graph

# Adjacency matrix (dense graphs, O(1) edge lookup needed)
matrix = [[0] * n for _ in range(n)]
matrix[u][v] = 1  # or weight
```

### BFS — Shortest Path (Unweighted)
```python
from collections import deque

def bfs(graph, start, target):
    queue = deque([(start, [start])])
    visited = {start}
    while queue:
        node, path = queue.popleft()
        if node == target:
            return path
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))
    return None

# BFS template (distance tracking)
def bfs_distance(graph, start):
    dist = {start: 0}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in dist:
                dist[neighbor] = dist[node] + 1
                queue.append(neighbor)
    return dist
```

### DFS — Cycle Detection, Connected Components
```python
def dfs(graph, node, visited=None):
    if visited is None: visited = set()
    visited.add(node)
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)
    return visited

# Topological sort (DFS-based, for DAGs)
def topo_sort(graph, n):
    visited, result = set(), []
    def dfs(node):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)
        result.append(node)
    for i in range(n):
        if i not in visited:
            dfs(i)
    return result[::-1]

# Detect cycle in directed graph
def has_cycle(graph, n):
    WHITE, GRAY, BLACK = 0, 1, 2
    color = [WHITE] * n
    def dfs(node):
        color[node] = GRAY
        for neighbor in graph[node]:
            if color[neighbor] == GRAY: return True  # back edge = cycle
            if color[neighbor] == WHITE and dfs(neighbor): return True
        color[node] = BLACK
        return False
    return any(dfs(i) for i in range(n) if color[i] == WHITE)
```

### Dijkstra's Algorithm
```python
import heapq

def dijkstra(graph, start):
    # graph[u] = [(weight, v), ...]
    dist = {start: 0}
    heap = [(0, start)]
    while heap:
        d, node = heapq.heappop(heap)
        if d > dist.get(node, float('inf')): continue
        for weight, neighbor in graph[node]:
            new_dist = d + weight
            if new_dist < dist.get(neighbor, float('inf')):
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))
    return dist
```

### Union-Find (Disjoint Set Union)
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.components = n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py: return False
        if self.rank[px] < self.rank[py]: px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]: self.rank[px] += 1
        self.components -= 1
        return True

    def connected(self, x, y):
        return self.find(x) == self.find(y)
```

### When to Use Graphs
| Scenario | Structure/Algorithm |
|----------|---------------------|
| Shortest path, unweighted | BFS |
| Shortest path, weighted (non-negative) | Dijkstra |
| Shortest path, negative weights | Bellman-Ford |
| All-pairs shortest path | Floyd-Warshall |
| Detect cycle (undirected) | Union-Find or DFS |
| Detect cycle (directed) | DFS with coloring |
| Topological ordering | Kahn's (BFS) or DFS |
| Connected components | BFS/DFS or Union-Find |
| Minimum spanning tree | Kruskal's (Union-Find) or Prim's |
| Grid problems | BFS (shortest path), DFS (flood fill) |

---

## Hash Maps / Hash Tables

### Operations
```python
# Python dict
d = {}
d['key'] = 'value'      # O(1) avg
val = d.get('key', default)  # O(1) avg — use get() to avoid KeyError
del d['key']             # O(1) avg
'key' in d              # O(1) avg
len(d)                  # O(1)

# Common patterns
from collections import defaultdict, Counter

# defaultdict — no KeyError on missing keys
freq = defaultdict(int)
for char in string:
    freq[char] += 1

# Counter — specialized frequency map
c = Counter("hello world")
c.most_common(3)  # Top 3 most frequent
c['l']            # 3

# Two-sum pattern
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

```javascript
// JS Map (any key type, maintains insertion order)
const map = new Map();
map.set('key', 'value');   // O(1)
map.get('key');            // O(1)
map.has('key');            // O(1)
map.delete('key');         // O(1)
map.size;                  // O(1)

// Iterate
for (const [k, v] of map) { ... }

// Object (string/symbol keys only)
const obj = {};
obj['key'] = 'value';
```

### Hash Map Tradeoffs
| Pros | Cons |
|------|------|
| O(1) avg lookup, insert, delete | O(n) worst case (hash collisions) |
| Flexible key types | Unordered (use TreeMap if order needed) |
| Great for frequency counting | More memory than array |
| Enables O(n) solutions to O(n²) problems | Key must be hashable |

### When to Use
- **Two-sum / complement lookup**: Cache seen values
- **Frequency counting**: `Counter` or `defaultdict(int)`
- **Caching / memoization**: `@lru_cache` or manual dict
- **Group by property**: `defaultdict(list)` — group anagrams, etc.
- **Deduplicate**: Use set (hash set)
- **O(1) lookup**: When you're doing repeated element lookups

### Common Patterns
```python
# Group anagrams
from collections import defaultdict
def group_anagrams(strs):
    groups = defaultdict(list)
    for s in strs:
        groups[tuple(sorted(s))].append(s)
    return list(groups.values())

# LRU Cache (dict + doubly linked list, or use OrderedDict)
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    if n <= 1: return n
    return fib(n-1) + fib(n-2)

# Using OrderedDict for LRU
from collections import OrderedDict
class LRUCache:
    def __init__(self, capacity):
        self.cap = capacity
        self.cache = OrderedDict()

    def get(self, key):
        if key not in self.cache: return -1
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.cap:
            self.cache.popitem(last=False)
```

---

## Heaps / Priority Queues

```python
import heapq

# Min-heap (Python default)
heap = []
heapq.heappush(heap, 3)
heapq.heappush(heap, 1)
heapq.heappush(heap, 2)
heapq.heappop(heap)   # Returns 1

# Build heap from list — O(n)
heap = [3, 1, 4, 1, 5, 9]
heapq.heapify(heap)   # In-place, O(n)

# Max-heap: negate values
heapq.heappush(heap, -value)
max_val = -heapq.heappop(heap)

# K largest elements — O(n log k)
def k_largest(nums, k):
    return heapq.nlargest(k, nums)

# Heap with custom key (min by second element)
heap = []
heapq.heappush(heap, (priority, value))

# Merge k sorted lists
def merge_k_sorted(lists):
    heap = []
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))
    result = []
    while heap:
        val, i, j = heapq.heappop(heap)
        result.append(val)
        if j + 1 < len(lists[i]):
            heapq.heappush(heap, (lists[i][j+1], i, j+1))
    return result
```

### When to Use Heap
- K largest / K smallest elements
- Merge K sorted arrays/lists
- Continuously track median (two heaps: max-heap for lower half, min-heap for upper)
- Task scheduling with priorities
- Dijkstra's / Prim's algorithms
- "Next best" problems where you process in priority order

---

## Tries

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):  # O(m) where m = len(word)
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word):  # O(m)
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end

    def starts_with(self, prefix):  # O(m)
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
```

### When to Use Trie
- Autocomplete / prefix search
- Word dictionary problems
- Longest common prefix
- Counting words with a given prefix
- IP routing (longest prefix match)
- Word search in grid (instead of hash set)

---

## Decision Guide: Which Data Structure?

| Need | Use |
|------|-----|
| Fast lookup by key | Hash Map |
| Ordered data, range queries | BST / Sorted Array |
| Rapidly get min/max | Heap |
| LIFO (undo, call stack) | Stack (list or deque) |
| FIFO (BFS, work queue) | Queue (deque) |
| Prefix matching | Trie |
| Dynamic set membership | Hash Set |
| Connected components | Union-Find |
| Matrix/grid | 2D Array |
| Fast front + back operations | Deque |
| Frequent middle insertions | Linked List |
| Range sum queries | Prefix Sum or Fenwick Tree |
| Cache with eviction | LRU (HashMap + Doubly Linked List) |
