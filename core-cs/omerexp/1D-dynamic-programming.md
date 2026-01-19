## 🧩 What is 1D Top-Down DP?

**Top-down DP** (also called **memoization**) is a recursive approach where you:

1. Define a function that represents the solution to a subproblem.
    
2. Use recursion to break the problem into smaller subproblems.
    
3. Store (memoize) results of subproblems in a **1D array** (or dictionary) so that you don’t recompute them.
    

“1D” means the state (the variable that defines the subproblem) is **a single integer** — e.g., `dp[i]` represents the best or number of ways/solutions up to index or value `i`.

---

## 🧠 Typical Example Structure

You often see this in problems like:

- Fibonacci numbers (`dp[i] = dp[i-1] + dp[i-2]`)
    
- Minimum cost climbing stairs
    
- Coin change (when indexed by target value)
    
---

## 🧱 General Template

Here’s a **generic top-down (memoized) DP** pattern in Python:

def solve(n):
    # 1️⃣ Base cases
    if n == 0:
        return base_value_0
    if n == 1:
        return base_value_1
    
    # 2️⃣ Check memo table
    if dp[n] != -1:
        return dp[n]
    
    # 3️⃣ Recurrence relation (depends on problem)
    # Example: dp[n] = f(solve(n-1), solve(n-2), ...)
    dp[n] = combine(solve(n-1), solve(n-2))
    
    # 4️⃣ Return the memoized result
    return dp[n]

# Setup
N = some_limit
dp = [-1] * (N + 1)  # -1 means “uncomputed”

# Call
result = solve(N)
print(result)


---

## 💡 Example: Fibonacci (Classic 1D Top-Down DP)

def fib(n):
    if n <= 1:
        return n
    if dp[n] != -1:
        return dp[n]
    dp[n] = fib(n-1) + fib(n-2)
    return dp[n]

n = 10
dp = [-1] * (n + 1)
print(fib(n))  # Output: 55


---

## ⚙️ Key Points

- **Top-down** = recursion + memoization
    
- **Bottom-up** = iterative tabulation
    
- Always define:
    
    1. The **state** (`dp[i]` means what?)
        
    2. The **base cases**
        
    3. The **recurrence relation**
        
    4. The **memoization storage** (`dp` array)
	    
---
