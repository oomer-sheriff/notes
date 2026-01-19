
---

## 🧠 **Concept: Greedy with Sorting**

A **greedy algorithm** makes the _locally optimal choice_ at each step, hoping it leads to a _globally optimal solution_.  
When combined with **sorting**, this pattern often helps structure the choices efficiently.

Typical steps:

1. **Sort** the data by some key (e.g., value, weight, end time, ratio, etc.).
    
2. **Iterate** through the sorted data.
    
3. **Select** or **skip** items greedily based on some condition.
    

---

## 💡 **Common Use Cases**

- **Activity Selection / Interval Scheduling** (select max number of non-overlapping intervals)
    
- **Job Sequencing / Scheduling Problems**
    
- **Minimum number of coins for change** (if the coin system is canonical)
    
- **Assigning tasks or matching pairs** (like matching intervals or minimizing absolute differences)
    

---

## 📘 **Example Problem**

### 🧩 Problem:

You are given `n` activities with start and end times.  
Select the **maximum number of non-overlapping activities** that can be performed by a single person.

**Input:**

`n = 6 activities = [(5, 9), (1, 2), (3, 4), (0, 6), (5, 7), (8, 9)]`

Each pair is `(start, end)` time.

---

### ⚙️ **Approach (Greedy with Sorting)**

1. **Sort** the activities by their **ending time**.
    
2. **Select** the first activity.
    
3. For each next activity:
    
    - If its start time ≥ end time of the last selected activity → **select it**.
        

---

### ✅ **Solution:**

#### Python Implementation

`def max_activities(activities):     # Step 1: Sort by ending time     activities.sort(key=lambda x: x[1])      selected = []     last_end = -1      # Step 2: Greedily pick non-overlapping activities     for start, end in activities:         if start >= last_end:             selected.append((start, end))             last_end = end      return selected  # Example activities = [(5, 9), (1, 2), (3, 4), (0, 6), (5, 7), (8, 9)] result = max_activities(activities) print("Selected activities:", result)`

**Output:**

`Selected activities: [(1, 2), (3, 4), (5, 7), (8, 9)]`

✅ 4 activities can be performed.

---

## 🧩 **Template: Greedy with Sorting**

You can use this generic structure for most problems that fit this pattern:

`def greedy_with_sorting(items, key_function, condition):     # Step 1: Sort based on a key     items.sort(key=key_function)          # Step 2: Initialize     result = []     last_chosen = None  # or some initial value          # Step 3: Iterate and apply greedy choice     for item in items:         if condition(item, last_chosen):             result.append(item)             last_chosen = item          return result`

### Example usage

For the activity selection:

`greedy_with_sorting(     items=activities,     key_function=lambda x: x[1],     condition=lambda cur, last: last is None or cur[0] >= last[1] )`

---

## 🧭 **Key Takeaways**

- Always **sort first** based on a greedy-relevant property.
    
- Make the **locally optimal** decision step by step.
    
- Keep track of the **state** (like last selected, remaining capacity, etc.).
    
- Works best when the **greedy choice property** and **optimal substructure** hold.