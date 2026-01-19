## 🕸️ 1. Graph-Style DP (DP on Graphs / DAGs)

---

### 🧩 What It Is

“**Graph-style DP**” is used when your problem can be modeled as a **graph**, and each state depends on other **connected states** (edges).

Typical in:

- Longest/shortest path in a DAG
    
- Counting paths in a DAG
    
- Game DP (transitions between states)
    
- Prerequisite problems (topological order)
    

Here, you treat each **node** as a DP state.

---

### 🧠 Idea

If you have a directed acyclic graph (DAG), define:

`dp[u] = best value (e.g., longest path, number of ways, etc.) starting from node u`

Then recursively:

`dp[u] = combine(dp[v] for all v in neighbors(u))`

---

### 🧱 General Template (Top-Down with Memoization)

from collections import defaultdict

def dfs(u):
    if dp[u] != -1:
        return dp[u]
    
    # Base case (no outgoing edges)
    if not graph[u]:
        dp[u] = base_value
        return dp[u]
    
    # Recurrence: combine over neighbors
    dp[u] = combine([dfs(v) for v in graph[u]])
    return dp[u]

# Setup
n = number_of_nodes
graph = defaultdict(list)
# Fill graph[u].append(v) for all edges u -> v
dp = [-1] * n

# Compute for all or target node
for u in range(n):
    dfs(u)

---

### 💡 Example: Longest Path in a DAG

`def dfs(u):`
    `if dp[u] != -1:`
        `return dp[u]`
    `if not graph[u]:`
        `dp[u] = 0`
        `return 0`
    `dp[u] = 1 + max(dfs(v) for v in graph[u])`
    `return dp[u]`

`graph = {`
    `0: [1, 2],`
    `1: [3],`
    `2: [3],`
    `3: []`
`}`
`dp = [-1] * 4`
`print(max(dfs(i) for i in range(4)))  # Output: 2 (0->1->3 or 0->2->3)`

---

## 🧭 2. Matrix-Style Traversal DP (Grid DP)

---

### 🧩 What It Is

**Matrix-style DP** is used for problems on a **2D grid**, where you move in directions (up/down/left/right) and compute values based on **neighboring cells**.

Examples:

- Minimum path sum
    
- Number of paths
    
- Maximum gold collected
    
- Unique paths with obstacles
    

---

### 🧠 Idea

You define a function like:

`dp[r][c] = best value achievable starting at (r, c)`

Then recursively compute it based on possible **moves** (neighbors).

---

### 🧱 General Template (Top-Down with Memoization)

def dfs(r, c):
    # 1️⃣ Bounds check
    if r < 0 or r >= R or c < 0 or c >= C:
        return invalid_value  # e.g., inf or 0
    
    # 2️⃣ Base case
    if base_condition(r, c):
        return base_value
    
    # 3️⃣ Memo check
    if dp[r][c] != -1:
        return dp[r][c]
    
    # 4️⃣ Transitions (usually 2 or 4 directions)
    dp[r][c] = combine([
        dfs(r + 1, c),
        dfs(r, c + 1)
    ])
    
    return dp[r][c]

# Setup
R, C = len(grid), len(grid[0])
dp = [[-1] * C for _ in range(R)]
result = dfs(start_row, start_col)

---

### 💡 Example: Minimum Path Sum in a Grid

`def dfs(r, c):`
    `if r == R - 1 and c == C - 1:`
        `return grid[r][c]`
    `if r >= R or c >= C:`
        `return float('inf')`
    `if dp[r][c] != -1:`
        `return dp[r][c]`
    
    `down = dfs(r + 1, c)`
    `right = dfs(r, c + 1)`
    `dp[r][c] = grid[r][c] + min(down, right)`
    `return dp[r][c]`

`grid = [`
    `[1, 3, 1],`
    `[1, 5, 1],`
    `[4, 2, 1]`
`]`
`R, C = len(grid), len(grid[0])`
`dp = [[-1] * C for _ in range(R)]`
`print(dfs(0, 0))  # Output: 7`

---

## ⚙️ Summary Table

|Type|State|Transition Source|Typical Examples|
|---|---|---|---|
|**1D DP**|`dp[i]`|Smaller indices|Fibonacci, coin change|
|**2D DP**|`dp[i][j]`|Two variables (strings, indices)|LCS, edit distance|
|**Graph DP**|`dp[u]`|Neighboring nodes|Longest path in DAG, path counting|
|**Matrix DP**|`dp[r][c]`|Neighboring cells|Grid traversal, min path sum|

---