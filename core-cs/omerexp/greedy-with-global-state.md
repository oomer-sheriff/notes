## 🧠 **Concept: Greedy with Global State**

**Greedy with Global State** algorithms make local decisions **based on a global condition or structure that evolves** — rather than just the current item or sorted order.

> In short: you’re always picking the best option _globally available so far_, not just the next in order.

This usually involves **tracking a global data structure** (like a heap, set, or priority queue) that stores possible choices, and always selecting the “best” one at each step.

---

## 💡 **When to Use**

Use **greedy with global state** when:

- Decisions depend on the **current global configuration**.
    
- The best move is not necessarily the _next_ or _sorted_ one.
    
- You need to repeatedly pick the **best among many options** that change dynamically.
    

---

## 🧩 **Common Examples**

|Problem|Global State Used|Description|
|---|---|---|
|**Dijkstra’s Algorithm**|Min-heap of (distance, node)|Always pick next node with smallest distance|
|**Prim’s MST Algorithm**|Min-heap of edges|Always pick smallest-weight edge that connects a new node|
|**Huffman Coding**|Min-heap of frequencies|Combine two smallest freq nodes repeatedly|
|**Interval Scheduling with Dynamic Updates**|Priority queue|Continuously pick optimal interval|

---

## 📘 **Example Problem: Dijkstra’s Algorithm**

### 🧩 Problem:

Given a weighted graph with non-negative edges, find the **shortest distance** from a start node to all other nodes.

---

### ⚙️ **Approach (Greedy with Global State)**

1. Initialize all distances as infinity except start = 0.
    
2. Keep a **min-heap (priority queue)** of `(distance, node)`.
    
3. At each step:
    
    - Pop the node with the smallest distance (global best choice).
        
    - For each neighbor, relax the edge if a shorter path is found.
        
    - Push updated distances into the heap.
        
4. Continue until heap is empty.
    

---

### ✅ **Solution:**

#### Python Implementation

`import heapq  def dijkstra(graph, start):     # graph: adjacency list -> {node: [(neighbor, weight), ...]}     n = len(graph)     dist = {node: float('inf') for node in graph}     dist[start] = 0      pq = [(0, start)]  # (distance, node)      while pq:         current_dist, node = heapq.heappop(pq)          # Skip if we already found a better path         if current_dist > dist[node]:             continue          # Relax edges         for neighbor, weight in graph[node]:             new_dist = current_dist + weight             if new_dist < dist[neighbor]:                 dist[neighbor] = new_dist                 heapq.heappush(pq, (new_dist, neighbor))      return dist  # Example graph graph = {     'A': [('B', 1), ('C', 4)],     'B': [('C', 2), ('D', 5)],     'C': [('D', 1)],     'D': [] }  result = dijkstra(graph, 'A') print(result)`

**Output:**

`{'A': 0, 'B': 1, 'C': 3, 'D': 4}`

---

## 🧩 **Template: Greedy with Global State**

You can adapt this template for problems like Prim’s MST, Dijkstra, or Huffman coding:

`import heapq  def greedy_with_global_state(initial_state, get_neighbors, initial_items):     pq = initial_items  # priority queue     heapq.heapify(pq)     state = initial_state      while pq:         priority, item = heapq.heappop(pq)          if not valid(item, state):             continue          state = update_state(item, state)          for new_item in get_neighbors(item, state):             heapq.heappush(pq, new_item)      return state`

---

## 🧭 **Key Takeaways**

|Feature|Description|
|---|---|
|**Core idea**|Always pick globally best next step using a data structure|
|**Common data structures**|Heap, set, map|
|**When useful**|Dynamic updates, shortest paths, optimal merging|
|**Examples**|Dijkstra, Prim, Huffman coding|

---

## ⚖️ **Summary Comparison**

| Type                         | Uses Sorting? | Global State? | Example Problem           |
| ---------------------------- | ------------- | ------------- | ------------------------- |
| **Greedy with Sorting**      | ✅ Yes         | ❌ No          | Activity selection        |
| **Greedy without Sorting**   | ❌ No          | ❌ No          | Stock buy/sell            |
| **Greedy with Global State** | ❌ No          | ✅ Yes         | Dijkstra / Prim / Huffman |