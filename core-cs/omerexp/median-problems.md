# Median & Weighted Median Problems

Finding the "middle" element or minimizing total distance/cost.

## 1. Median of a Data Stream (Two Heaps)
**Goal**: Find median of a running stream of numbers.
**Data Structure**:
*   `small`: Max-Heap (stores the smaller half of numbers).
*   `large`: Min-Heap (stores the larger half).
**Balance Property**: `len(small) == len(large)`  OR `len(small) == len(large) + 1`.

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = [] # Max Heap (invert numbers)
        self.large = [] # Min Heap

    def addNum(self, num: int) -> None:
        # Python heaps are min-heaps. Use -num for max-heap behavior
        heapq.heappush(self.small, -num)
        
        # Ensure every element in small is <= every element in large
        if self.small and self.large and (-self.small[0] > self.large[0]):
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
            
        # Handle size imbalance
        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        if len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2.0
```

## 2. QuickSelect (Kth Largest/Smallest)
**Goal**: Find Kth element in O(N) average time without full sort.
**Concept**: Partitioning (like QuickSort).
*   Pick pivot.
*   Partition array into `Left (< pivot)`, `Right (> pivot)`.
*   If `k` is in Left size, recurse left. Else recurse right.

```python
def find_kth_largest(nums, k):
    k = len(nums) - k # Convert to Kth smallest index
    
    def quick_select(l, r):
        pivot, p = nums[r], l
        for i in range(l, r):
            if nums[i] <= pivot:
                nums[p], nums[i] = nums[i], nums[p]
                p += 1
        nums[p], nums[r] = nums[r], nums[p]
        
        if p > k: return quick_select(l, p - 1)
        elif p < k: return quick_select(p + 1, r)
        else: return nums[p]
        
    return quick_select(0, len(nums) - 1)
```

## 3. Median of Two Sorted Arrays
**Goal**: Find median of two sorted arrays in O(log(min(N, M))).
**Logic**: Binary Search on the partition of the smaller array.
*   We want to partition `A` and `B` such that `LeftPart` has half elements and `RightPart` has half.
*   Condition: `A[partA-1] <= B[partB]` AND `B[partB-1] <= A[partA]`.

## 4. Weighted Median
**Problem**: Given elements `x` with weights `w`, find `y` that minimizes `sum(w_i * |x_i - y|)`.
**Solution**:
1.  Sort elements by value `x`.
2.  Compute total weight `W`.
3.  Accumulate weights from sorted list. The first element where `cumulative_weight >= W / 2` is the weighted median.

**Why?**
Standard median minimizes `sum(|x_i - y|)`. Weighted median just treats each `x_i` as occurring `w_i` times.

```python
def weighted_median(items):
    # items = [(value, weight), ...]
    items.sort() # Sort by value
    
    total_weight = sum(w for v, w in items)
    target = total_weight / 2.0
    
    current_weight = 0
    for val, weight in items:
        current_weight += weight
        if current_weight >= target:
            return val
    return items[-1][0]
```

### 1D Optimal Meeting Point
**Problem**: Minimize distance to all friends on a 1D line.
**Answer**: Standard Median.

### 2D Optimal Meeting Point (Manhattan Distance)
**Problem**: Minimize `|x - xi| + |y - yi|`.
**Answer**:
*   Best X = Median of all X coordinates.
*   Best Y = Median of all Y coordinates.
*   Calculate independently.
