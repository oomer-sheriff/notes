# Advanced Greedy Patterns

Beyond basic sorting, greedy algorithms often involve tracking reachability, balance, or simulation.

## 1. Jump Game Pattern (Reachability)
**Core Logic**: "How far can I reach from here?" and "Can I reach the end?"

### Jump Game I (Can Reach End?)
*   **Analysis**: Iterate through array. Maintain `max_reach`.
*   **Condition**: If current index `i > max_reach`, we are stuck. Update `max_reach = max(max_reach, i + nums[i])`.

```python
def can_jump(nums):
    max_reach = 0
    for i, jump in enumerate(nums):
        if i > max_reach:
            return False
        max_reach = max(max_reach, i + jump)
    return True
```

### Jump Game II (Min Jumps)
*   **Analysis**: We need BFS-like layers. We jump in "windows".
*   **Variables**:
    *   `jumps`: Count of jumps.
    *   `current_end`: The farthest we can reach with *current* number of jumps.
    *   `farthest`: The farthest we can reach with *current + 1* jumps.
*   **Logic**: Iterate. Update `farthest`. When `i == current_end`, we MUST jump (increment `jumps`), and update `current_end = farthest`.

```python
def jump(nums):
    jumps = 0
    current_end = 0
    farthest = 0
    # Stop at len(nums) - 2 because if we are at the last index, we don't need to jump again
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:
            jumps += 1
            current_end = farthest
    return jumps
```

## 2. Load Balancing / Flow (Super Washing Machines)
**Core Logic**: The bottleneck is the point with the maximum "throughput" or "imbalance" passing through it.
**Concept**: Think of flow between machines. The answer is usually determined by the maximum load passing through any single boundary.

### Super Washing Machines Strategy
*   **Goal**: Make all machines have `target` dresses.
*   **Check**: If `total % n != 0`, impossible.
*   **Flow**: For each machine, calculate `balance = dresses[i] - target`.
*   **Prefix Sum**: The sum of `balance` from `0` to `i` represents the total flow that must pass between machine `i` and `i+1`.
*   **Result**: The max of `abs(prefix_balance)` (flow) and `balance` (if a machine has too many, it can only offload one per step).

```python
def find_min_moves(machines):
    total = sum(machines)
    n = len(machines)
    if total % n != 0: return -1
    
    target = total // n
    moves = 0
    curr_balance = 0
    
    for dress in machines:
        # Flow needed to equalize this machine relative to target
        diff = dress - target
        curr_balance += diff # Cumulative flow passing through here
        
        # Max moves is determined by:
        # 1. The sheer volume passing through a point (abs(curr_balance))
        # 2. Or a single machine having to unload massive excess (diff)
        moves = max(moves, abs(curr_balance), diff)
        
    return moves
```

## 3. Gas Station (Circuit)
**Core Logic**: "If sum(gas) < sum(cost), impossible. Otherwise, a solution exists."
**Greedy Choice**: If running `tank < 0` at index `i`, then no station from `start` to `i` can be the starting point. Reset `start` to `i + 1`.

```python
def can_complete_circuit(gas, cost):
    if sum(gas) < sum(cost): return -1
    
    start = 0
    tank = 0
    for i in range(len(gas)):
        tank += gas[i] - cost[i]
        if tank < 0:
            # Cannot reach i from 'start'. 
            # Reset start to next station and reset tank
            start = i + 1
            tank = 0
    return start
```

## 4. Candy (Two-Pass Greedy)
**Problem**: Children with higher ratings get more candy than neighbors.
**Logic**: Satisfy left neighbor condition, then right neighbor condition.
1.  **Left Pass**: If `ratings[i] > ratings[i-1]`, then `candies[i] = candies[i-1] + 1` (else 1).
2.  **Right Pass**: If `ratings[i] > ratings[i+1]`, make sure `candies[i]` is also greater than `candies[i+1]` (take `max`).

```python
def candy(ratings):
    n = len(ratings)
    candies = [1] * n
    
    # Left to Right
    for i in range(1, n):
        if ratings[i] > ratings[i-1]:
            candies[i] = candies[i-1] + 1
            
    # Right to Left
    for i in range(n-2, -1, -1):
        if ratings[i] > ratings[i+1]:
            candies[i] = max(candies[i], candies[i+1] + 1)
            
    return sum(candies)
```
