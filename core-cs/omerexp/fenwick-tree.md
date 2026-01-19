# Fenwick Tree (Binary Indexed Tree)

A data structure that provides efficient methods for calculation and manipulation of the prefix sums of a table of values.

## 1. Why?
*   **Problem**: Given an array, calculate prefix sums (sum from 0 to i) and update elements efficiently.
*   **Array**: Update O(1), Prefix Sum O(N).
*   **Prefix Sum Array**: Update O(N), Prefix Sum O(1).
*   **Fenwick Tree**: **Update O(log N), Prefix Sum O(log N)**.

Less space overhead than Segment Trees and easier to implement, but typically only supports distinct invertible operations (like Sum, XOR). Min/Max is harder.

## 2. Key Concept
Every number can be represented as a sum of powers of 2. Fenwick tree stores partial sums covering ranges defined by these powers of 2 (isolating LSB).

**Index Mapping**: usually 1-based indexing is easier to implement.

*   `update(i, delta)`: Adds `delta` to index `i` and all its ancestors that cover `i`. (Add LSB to climb up).
*   `query(i)`: Sum from 1 to `i`. (Subtract LSB to climb down/accumulate).

## 3. Implementation Template (Python)

```python
class FenwickTree:
    def __init__(self, size):
        # 1-based indexing, so size + 1
        self.tree = [0] * (size + 1)

    def update(self, i, delta):
        """Adds delta to element at index i (0-based inputs handled by +1)."""
        i += 1  # Convert to 1-based
        while i < len(self.tree):
            self.tree[i] += delta
            i += i & (-i)  # Add LSB to move to parent

    def query(self, i):
        """Returns prefix sum up to index i (inclusive)."""
        i += 1  # Convert to 1-based
        s = 0
        while i > 0:
            s += self.tree[i]
            i -= i & (-i)  # Subtract LSB to move to previous range
        return s

    def range_query(self, left, right):
        """Returns sum of nums[left...right] inclusive."""
        return self.query(right) - self.query(left - 1)

# Usage
# ft = FenwickTree(5)
# ft.update(2, 5) # index 2 += 5
# print(ft.query(2)) # Sum [0..2]
```

## 4. Complexity
*   **Time**: O(log N) for both update and query.
*   **Space**: O(N).
