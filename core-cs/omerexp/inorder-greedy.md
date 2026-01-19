## 🧠 **Concept: Greedy Without Sorting**

In **greedy without sorting**, we **don’t reorder data upfront**.  
Instead, we repeatedly choose the best possible option _at each step_ according to a greedy rule — often using **iteration**, **a heap**, or **a decision process**.

This approach works when:

- The order of input already defines progression (like time, position, or sequence).
    
- You must decide _online_ (you can’t sort because future data is unknown).
    
- Sorting doesn’t help the greedy logic (e.g., you choose max/min each iteration dynamically).
    

---

## 💡 **Common Use Cases**

|Problem Type|Example|
|---|---|
|**Online / Sequential decisions**|Gas station refueling, jump game, robot path, stock buy-sell|
|**Dynamic local decisions**|Fractional knapsack (when sorted by ratio dynamically), Huffman coding|
|**Optimization by running total**|Minimum jumps, minimizing waiting time dynamically|

---

## 📘 **Example Problem**

### 🧩 Problem:

You are given a list of daily stock prices.  
You can buy and sell the stock multiple times (buy before sell).  
Find the **maximum profit** you can achieve.

**Input:**

`prices = [7, 1, 5, 3, 6, 4]`

---

### ⚙️ **Approach (Greedy without Sorting)**

At each step:

- If tomorrow’s price is higher than today’s → **buy today and sell tomorrow**.
    
- Add up all such profits.
    

We don’t need sorting because prices are already in **time order**.

---

### ✅ **Solution:**

#### Python Implementation

`def max_profit(prices):     profit = 0     for i in range(1, len(prices)):         if prices[i] > prices[i - 1]:             profit += prices[i] - prices[i - 1]     return profit  # Example prices = [7, 1, 5, 3, 6, 4] print("Maximum Profit:", max_profit(prices))`

**Output:**

`Maximum Profit: 7`

Explanation:

- Buy at 1, sell at 5 → +4
    
- Buy at 3, sell at 6 → +3  
    Total profit = 7 ✅
    

---

## 🧩 **Template: Greedy Without Sorting**

You can use this pattern for many problems that require sequential decision-making.

`def greedy_without_sorting(data, condition, update):     state = initialize_state(data)     result = 0      for i in range(len(data)):         if condition(data, i, state):             result = update(result, data, i, state)          return result`

### Example usage

For the stock problem:

`greedy_without_sorting(     data=prices,     condition=lambda data, i, state: i > 0 and data[i] > data[i-1],     update=lambda result, data, i, state: result + (data[i] - data[i-1]) )`

---

## 🧭 **Key Takeaways**

- No sorting needed when:
    
    - Input order is meaningful.
        
    - Choices depend only on **current and next** items.
        
    - Future choices are not pre-optimized by sorting.
        
- Works great for **online** or **time-based** problems.
    

---

### ⚖️ **Summary Table: Greedy with vs without Sorting**

| Feature           | With Sorting                          | Without Sorting                          |
| ----------------- | ------------------------------------- | ---------------------------------------- |
| **Preprocessing** | Sorts by key (like end time or ratio) | No sorting — uses input order            |
| **Use case**      | Scheduling, selecting, pairing        | Time-based, cumulative, online decisions |
| **Example**       | Activity Selection                    | Stock Buy & Sell                         |
| **Focus**         | Order before decision                 | Decision during traversal                |