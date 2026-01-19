## 🧩 What is 2D Top-Down DP?

**2D top-down DP** (memoization) is a recursive approach where the subproblem depends on **two variables**, often represented as `dp[i][j]`.

You:

1. Define a recursive function `solve(i, j)` that represents the solution for subproblem `(i, j)`.
    
2. Recursively compute smaller subproblems.
    
3. Store results in a **2D memo table** (e.g., list of lists or dictionary).
    
4. Reuse previously computed results to avoid recomputation.
    

---

## 🧠 Common Use Cases

You’ll commonly use 2D DP when:

- Two parameters define the state, e.g.:
    
    - `i` = current index, `j` = remaining capacity (Knapsack)
        
    - `i` = index in string 1, `j` = index in string 2 (Edit distance, LCS)
        
    - `i`, `j` = grid coordinates (Pathfinding, Matrix DP)
        

---

## 🧱 General Template

Here’s the **general recursive + memoized** 2D DP structure:

def solve(i, j):
    # 1️⃣ Base cases
    if base_condition(i, j):
        return base_value

    # 2️⃣ Check memo
    if dp[i][j] != -1:
        return dp[i][j]
    
    # 3️⃣ Recurrence relation
    # dp[i][j] = combine(solve(...), solve(...))
    dp[i][j] = combine(
        solve(i - 1, j),
        solve(i, j - 1)
    )

    # 4️⃣ Return memoized result
    return dp[i][j]

# Setup
n, m = dimensions
dp = [[-1] * (m + 1) for _ in range(n + 1)]

# Call
result = solve(n, m)
print(result)


---

## 💡 Example: Longest Common Subsequence (LCS)

def lcs(i, j):
    # Base case: reached end of either string
    if i == len(s1) or j == len(s2):
        return 0

    # Memo check
    if dp[i][j] != -1:
        return dp[i][j]

    # If characters match
    if s1[i] == s2[j]:
        dp[i][j] = 1 + lcs(i + 1, j + 1)
    else:
        dp[i][j] = max(lcs(i + 1, j), lcs(i, j + 1))
    
    return dp[i][j]

s1 = "abcde"
s2 = "ace"
dp = [[-1] * (len(s2) + 1) for _ in range(len(s1) + 1)]
print(lcs(0, 0))  # Output: 3 ("ace")


---

## ⚙️ Key Points

- State = `dp[i][j]` → represents a subproblem involving **two indices/parameters**.
    
- Works best for problems involving **grids**, **pairs of strings**, or **2D decisions**.
    
- Time complexity ≈ `O(N * M)` (each pair `(i, j)` solved once).
    
- Memory = `O(N * M)` for the DP table.