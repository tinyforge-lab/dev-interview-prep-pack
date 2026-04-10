# Sorting Algorithms Cheat Sheet

## Quick Comparison Matrix

| Algorithm | Time (Best) | Time (Avg) | Time (Worst) | Space | Stable | In-Place | Primary Use Case |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Bubble Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | Yes | Educational only; tiny datasets |
| **Selection Sort** | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | No | Yes | Small datasets, minimizing swaps |
| **Insertion Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | Yes | Nearly sorted data; small arrays |
| **Merge Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | Yes | No | Linked lists, guaranteed $n \log n$ |
| **Quick Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ | $O(\log n)$ | No | Yes | General purpose (cache-friendly) |
| **Heap Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(1)$ | No | Yes | Memory-constrained environments |
| **Counting Sort** | $O(n+k)$ | $O(n+k)$ | $O(n+k)$ | $O(k)$ | Yes | No | Integers with small range ($k$) |
| **Radix Sort** | $O(dn)$ | $O(dn)$ | $O(dn)$ | $O(n+k)$ | Yes | No | Fixed-length integers/strings |
| **Tim Sort** | $O(n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | Yes | No | Real-world data (Python default) |

---

## 1. Bubble Sort
*Iterates repeatedly, swapping adjacent elements if they are in the wrong order.*

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped: break  # Optimization
    return arr
```

## 2. Selection Sort
*Selects the minimum element from the unsorted portion and swaps it to the beginning.*

```python
def selection_sort(arr):
    n = len(arr)
    for i in range(n):
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j
        arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr
```

## 3. Insertion Sort
*Builds the sorted array one item at a time by inserting elements into their correct position.*

```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
    return arr
```

## 4. Merge Sort
*Divide-and-conquer: splits array, sorts halves recursively, then merges them.*

```python
def merge_sort(arr):
    if len(arr) <= 1: return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    merged = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i]); i += 1
        else:
            merged.append(right[j]); j += 1
    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged
```

## 5. Quick Sort
*Divide-and-conquer using a pivot; elements < pivot go left, > pivot go right.*

```python
def quick_sort(arr):
    if len(arr) <= 1: return arr
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    mid = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort(left) + mid + quick_sort(right)
```

## 6. Heap Sort
*Uses a binary heap data structure to repeatedly extract the maximum element.*

```python
def heap_sort(arr):
    def sift(n, i):
        largest = i; l = 2 * i + 1; r = 2 * i + 2
        if l < n and arr[l] > arr[largest]: largest = l
        if r < n and arr[r] > arr[largest]: largest = r
        if largest != i:
            arr[i], arr[largest] = arr[largest], arr[i]
            sift(n, largest)

    for i in range(len(arr)//2 - 1, -1, -1): sift(len(arr), i)
    for i in range(len(arr)-1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]; sift(i, 0)
    return arr
```

## 7. Counting Sort
*Non-comparison sort; counts occurrences of each distinct value.*

```python
def counting_sort(arr):
    if not arr: return arr
    k = max(arr) - min(arr) + 1
    count = [0] * k
    for x in arr: count[x - min(arr)] += 1
    
    for i in range(1, k): count[i] += count[i-1]
    
    output = [None] * len(arr)
    for x in reversed(arr):
        output[count[x - min(arr)] - 1] = x
        count[x - min(arr)] -= 1
    return output
```

## 8. Radix Sort (LSD)
*Sorts by individual digits from least significant to most.*

```python
def radix_sort(arr):
    if not arr: return arr
    max_val = max(arr)
    exp = 1
    while max_val // exp > 0:
        count = [0] * 10
        for x in arr: 
            idx = (x // exp) % 10
            count[idx] += 1
        for i in range(1, 10): count[i] += count[i-1]
        
        output = [0] * len(arr)
        for x in reversed(arr):
            idx = (x // exp) % 10
            output[count[idx]-1] = x; count[idx] -= 1
        arr = list(output); exp *= 10
    return arr
```

## 9. Tim Sort (Python Built-in)
*Hybrid of Merge and Insertion sort. Adaptive to patterns in data.*

```python
# Usage: sorted(arr) or arr.sort()
# Implementation logic is internal to CPython runtime.
# Optimizes for "natural runs" (subsequences already sorted).

def tim_sort_example():
    arr = [5, 3, 8, 1, 9]
    # Returns new list
    result = sorted(arr) 
    # Sorts in-place
    arr.sort() 
    return result
```