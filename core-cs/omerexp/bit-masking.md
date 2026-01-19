# Bit Masking & Bit Manipulation

Efficient manipulation of data at the bit level. Fast and often used in competitive programming for state representation (bitwse DP) or optimization.

## 1. Bitwise Operators

*   `&` (AND): Both bits must be 1.
*   `|` (OR): At least one bit is 1.
*   `^` (XOR): Bits must be different (1 if diff, 0 if same). **Property**: `x ^ x = 0`, `x ^ 0 = x`.
*   `~` (NOT): Inverts bits (results in `-x - 1` in Two's Complement).
*   `<<` (Left Shift): Check logical left. Multiplies by 2. `5 << 1 = 10`.
*   `>>` (Right Shift): Divides by 2. `5 >> 1 = 2`.

## 2. Common Hacks & Operations

Assume 0-indexed `i`.

### Basic Operations
```python
# Check if ith bit is set
is_set = (n & (1 << i)) != 0

# Set ith bit (Turn to 1)
n = n | (1 << i)

# Unset ith bit (Turn to 0)
n = n & ~(1 << i)

# Toggle ith bit (Flip)
n = n ^ (1 << i)
```

### Advanced Tricks
```python
# Remove the lowest set bit
# useful for counting bits or traversing set bits
n = n & (n - 1)

# Get the lowest set bit (isolates the LSB)
lsb = n & -n

# Check if Power of 2 (has only one bit set)
is_power_of_two = (n > 0) and (n & (n - 1) == 0)

# Clear all bits from LSB to i (inclusive)
mask = ~((1 << (i + 1)) - 1)
n = n & mask
```

## 3. Built-in Functions (Python)

*   `bin(n)`: Binary string '0b101'.
*   `n.bit_count()` (Python 3.10+): Number of set bits.
*   `int.bit_length()`: Number of bits required to represent an integer (excluding sign and leading zeros).

## 4. Example Problem: Subsets (Power Set)

Generate all subsets of a list using bit masking. If `n` items, there are `2^n` subsets.

```python
def subsets(nums):
    n = len(nums)
    res = []
    
    # Iterate from 0 to 2^n - 1
    # Each number 'i' represents a subset mask
    for i in range(1 << n):
        subset = []
        for j in range(n):
            # Check if jth bit of i is set
            if (i >> j) & 1:
                subset.append(nums[j])
        res.append(subset)
    return res

# Usage
# subsets([1, 2, 3])
# [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
```

## 5. Example Problem: Single Number (XOR)

Given array where every element appears twice except one. Find that single one.
**Logic**: XORing a number with itself cancels out.

```python
def single_number(nums):
    res = 0
    for num in nums:
        res ^= num
    return res
```
