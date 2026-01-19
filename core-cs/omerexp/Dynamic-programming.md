dynamic programming or dp in short is a type of programming where the main answer can be broken down into a list of smaller sub problems, this helps in avoiding redundant work as we dont need to explore states that have already been used, we can simply reuse the states

there are two types of dynamic programming:
- top down dp
- bottom up dp

top down dp:
- this is arguably the easier variant of dp as it usually makes more sense to implement and reason about
- uses the recursive dfs recursion + memoization : storing outputs of states so they can be reused for calculating other states
- starts from the starting state returns at boundary conditions or base case
-advantages:
- easier to implement, 
- easier to reason about,
- faster to code up and optimize
- inbuilt lru_cache helps in bridging performance gaps
-disadvantages:
- recursive call stack takes up memory
- speed is slower
bottom up dp:
- this variant of dp is a more optimal variant of dp that uses table filling as its primary algorithm, but time and space complexity is generally similar to top down dp
- uses iteration + table filling to store results of smaller subproblems or states and iteratively uses these dependancies to build results of larger problems
- since in most languages iteration is more optimized than recursion ,bottom up dp is considered the norm in competetive programming 
-advantages:
- superior speed
-disadvantages:
- much harder to reason about and implement, generally for cp


from functools import lru_cache

def solve_dp(params):
    """
    Generic top-down DP structure.
    
    params: input parameters for the problem (e.g. n, array, etc.)
    """

    # Optional: Preprocess inputs or define constants here

    @lru_cache(None)  # Automatically memoize results
    def dp(state1, state2, ...):
        """
        Recursive function representing the state of the DP.
        Each argument defines the state variables.
        """

        # --- Base Case(s) ---
        if <base_condition>:
            return <base_value>

        # --- Recursive Case(s) ---
        # Compute the value using recursion on subproblems
        res = None
        
        # Example structure (min/max/sum over choices)
        res = min(  # or max, or sum, depending on problem
            dp(next_state1, ...) + cost1,
            dp(next_state2, ...) + cost2,
            ...
        )

        return res  # Memoization happens automatically due to lru_cache

    # --- Call the recursive function with initial state ---
    return dp(initial_state1, initial_state2, ...)

bottom up dp implementation example:


def solve_dp(params):
    """
    General bottom-up dynamic programming (tabulation) template.
    params: problem inputs (n, array, etc.)
    """

    # --- 1. Define DP dimensions ---
    # Example: dp[i] or dp[i][j] depending on problem
    n = <size_of_problem>
    dp = [0] * (n + 1)              # 1D example
    # dp = [[0] * (m + 1) for _ in range(n + 1)]   # 2D example

    # --- 2. Initialize base cases ---
    dp[0] = <base_value>            # or multiple base cases

    # --- 3. Fill the table iteratively ---
    for i in range(1, n + 1):       # loop order matters!
        # compute dp[i] based on smaller subproblems
        dp[i] = f(dp[i-1], dp[i-2], ..., params)

        # Example:
        # dp[i] = min(dp[i-1] + cost1, dp[i-2] + cost2)

    # --- 4. Return the result ---
    return dp[n]


