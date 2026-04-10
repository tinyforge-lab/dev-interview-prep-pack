# Algorithm Patterns Cheat Sheet

## 1. Two Pointers
**Use Case:** Sorted arrays, finding pairs, or removing elements in-place.
**Logic:** Maintain two pointers moving towards each other or at different speeds based on conditions.

```python
def pair_with_target_sum(arr, target):
    left, right = 0, len(arr) - 1
    while left < right:
        current_sum = arr[left] + arr[right]
        if current_sum == target:
            return [arr[left], arr[right]]
        elif current_sum > target:
            right -= 1 # Decrease sum
        else:
            left += 1  # Increase sum
    return []

# Time: O(N), Space: O(1)
```

## 2. Sliding Window
**Use Case:** Subarrays or substrings satisfying specific criteria.

### Fixed Size (Max Average)
```python
def find_max_average(nums, k):
    window_sum = sum(nums[:k])
    max_sum = window_sum
    
    for i in range(k, len(nums)):
        window_sum += nums[i] - nums[i-k] # Slide window
        max_sum = max(max_sum, window_sum)
        
    return max_sum / k

# Time: O(N), Space: O(1)
```

### Variable Size (Longest Substring Without Repeating Chars)
```python
def length_of_longest_substring(s):
    char_set = set()
    left = 0
    max_len = 0
    
    for right in range(len(s)):
        while s[right] in char_set:
            char_set.remove(s[left])
            left += 1 # Shrink from left
        char_set.add(s[right])
        max_len = max(max_len, right - left + 1)
        
    return max_len

# Time: O(N), Space: O(min(M, N)) where M is charset size
```

## 3. Fast & Slow Pointers (Tortoise and Hare)
**Use Case:** Cycle detection in linked lists or finding middle elements.

```python
class ListNode:
    def __init__(self, val=0): self.val = val; self.next = None

def has_cycle(head):
    if not head: return False
    slow, fast = head, head
    
    while fast and fast.next:
        slow = slow.next          # Move 1 step
        fast = fast.next.next     # Move 2 steps
        if slow == fast: 
            return True           # Cycle detected
    return False

# Time: O(N), Space: O(1)
```

## 4. Merge Intervals
**Use Case:** Merging overlapping intervals.
**Logic:** Sort by start time, iterate and merge if overlap exists.

```python
def merge_intervals(intervals):
    if not intervals: return []
    
    # Sort based on start time
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    
    for current in intervals[1:]:
        last_merged = merged[-1]
        # Check overlap
        if current[0] <= last_merged[1]:
            # Merge overlapping intervals
            last_merged[1] = max(last_merged[1], current[1])
        else:
            merged.append(current)
            
    return merged

# Time: O(N log N), Space: O(N)
```

## 5. Cyclic Sort
**Use Case:** Arrays containing numbers in range [1, N] or [0, N]. Used to find missing/duplicate numbers.
**Logic:** Place each number `x` at index `x-1`. Swap until current position is correct.

```python
def find_duplicate(nums):
    i = 0
    while i < len(nums):
        correct_idx = nums[i] - 1
        if nums[i] != nums[correct_idx]:
            # Swap to correct place
            nums[i], nums[correct_idx] = nums[correct_idx], nums[i]
        else:
            i += 1
            
    return nums[-1] # Last element should be the duplicate in this specific pattern

# Time: O(N), Space: O(1)
```

## 6. Linked List Reversal (Iterative)
**Use Case:** Reversing a linked list segment or full list.

```python
def reverse_list(head):
    prev, curr = None, head
    
    while curr:
        next_temp = curr.next     # Store next
        curr.next = prev          # Reverse pointer
        prev = curr               # Move prev forward
        curr = next_temp          # Move curr forward
        
    return prev

# Time: O(N), Space: O(1)
```

## 7. Tree BFS (Level Order Traversal)
**Use Case:** Processing nodes level by level.
**Logic:** Use a queue to track the current level's children.

```python
from collections import deque

def level_order(root):
    if not root: return []
    
    result = []
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        current_level = []
        
        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)
            
            if node.left:  queue.append(node.left)
            if node.right: queue.append(node.right)
            
        result.append(current_level)
    return result

# Time: O(N), Space: O(N) for the queue
```

## 8. Tree DFS (Pre/In/Post Order)
**Use Case:** Recursive traversal patterns, searching trees.

```python
class TreeNode:
    def __init__(self, val=0): self.val=val; self.left=None; self.right=None

# Pre-Order: Root -> Left -> Right
def dfs_preorder(root):
    if not root: return []
    res = [root.val] + dfs_preorder(root.left) + dfs_preorder(root.right)
    return res

# In-Order: Left -> Root -> Right (Sorted for BST)
def dfs_inorder(root):
    if not root: return []
    return dfs_inorder(root.left) + [root.val] + dfs_inorder(root.right)

# Post-Order: Left -> Right -> Root
def dfs_postorder(root):
    if not root: return []
    return dfs_postorder(root.left) + dfs_postorder(root.right) + [root.val]

# Time: O(N), Space: O(H) recursion stack (H=height)
```

## 9. Two Heaps Pattern
**Use Case:** Finding the median of a data stream or maintaining top K elements dynamically.
**Logic:** Maintain a Max-Heap for smaller half and Min-Heap for larger half.

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = [] # Max-heap (store negated values)
        self.large = [] # Min-heap

    def addNum(self, num):
        # Push to small heap first
        heapq.heappush(self.small, -num)
        
        # Balance heaps: max(small) <= min(large)
        if self.small and self.large and (-self.small[0] > self.large[0]):
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
            
        # Rebalance sizes (diff <= 1)
        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        elif len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)

    def findMedian(self):
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        return (-self.small[0] + self.large[0]) / 2

# Time: O(log N) for add, O(1) for median. Space: O(N).
```

## 10. Subsets (Backtracking)
**Use Case:** Generating all possible combinations or permutations.
**Logic:** Explore decision tree (include/exclude element).

```python
def subsets(nums):
    result = []
    
    def backtrack(start, path):
        # Base case: add current subset to result
        result.append(list(path))
        
        for i in range(start, len(nums)):
            path.append(nums[i])          # Include nums[i]
            backtrack(i + 1, path)        # Move to next index
            path.pop()                    # Backtrack (exclude nums[i])
            
    backtrack(0, [])
    return result

# Time: O(N * 2^N), Space: O(N * 2^N) for output storage
```

## 11. Binary Search Variants
**Use Case:** Finding elements in sorted arrays or determining boundaries.

### Standard Search
```python
def binary_search(nums, target):
    left, right = 0, len(nums) - 1
    
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target: return mid
        elif nums[mid] < target: left = mid + 1
        else: right = mid - 1
    return -1

# Time: O(log N), Space: O(1)
```

### Find First/Last Occurrence (Lower Bound)
```python
def find_first_occurrence(nums, target):
    left, right = 0, len(nums) - 1
    result = -1
    
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            result = mid
            right = mid - 1 # Continue searching left half for first occurrence
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return result

# Time: O(log N), Space: O(1)
```

## 12. Top K Elements (Heap)
**Use Case:** Finding the largest/smallest K elements dynamically or efficiently.
**Logic:** Use a Min-Heap of size K to keep track of top K candidates while iterating through the list.

```python
import heapq

def find_top_k_frequent(nums, k):
    count = {}
    
    # 1. Count frequencies (O(N))
    for num in nums:
        count[num] = count.get(num, 0) + 1
        
    heap = []
    
    # 2. Maintain Min-Heap of size K (O(N log K))
    for num, freq in count.items():
        heapq.heappush(heap, (freq, num))
        if len(heap) > k:
            heapq.heappop(heap)
            
    return [item[1] for item in heap]

# Time: O(N + N log K), Space: O(N