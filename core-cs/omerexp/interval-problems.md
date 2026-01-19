# Interval Problems

A specific subclass of greedy/sorting problems involving start and end times.

**Golden Rule**: Sort by **START time** (usually). Occasionally sort by end time (activity selection).

## 1. Standard Template
```python
intervals.sort(key=lambda x: x[0])
```

## 2. Merge Intervals
**Goal**: Merge overlapping intervals. `[[1,3],[2,6]] -> [[1,6]]`.
**Logic**:
1.  Sort by start.
2.  Iterate. If `current.start <= last.end`, they overlap. Merge by updating `last.end = max(last.end, current.end)`.
3.  Else, append `current` as new interval.

```python
def merge(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for current in intervals[1:]:
        last = merged[-1]
        if current[0] <= last[1]: # Overlap
            last[1] = max(last[1], current[1])
        else:
            merged.append(current)
    return merged
```

## 3. Insert Interval
**Goal**: Insert new interval into sorted non-overlapping list and merge if needed.
**Logic**: Process in 3 phases:
1.  **Left (No Overlap)**: `end < new_start`. Append to result.
2.  **Overlap**: `start <= new_end`. Merge `new_interval = [min(starts), max(ends)]`.
3.  **Right (No Overlap)**: `start > new_end`. Append remaining.

```python
def insert(intervals, newInterval):
    res = []
    i = 0
    n = len(intervals)
    
    # 1. Left of newInterval
    while i < n and intervals[i][1] < newInterval[0]:
        res.append(intervals[i])
        i += 1
        
    # 2. Overlapping
    while i < n and intervals[i][0] <= newInterval[1]:
        newInterval[0] = min(newInterval[0], intervals[i][0])
        newInterval[1] = max(newInterval[1], intervals[i][1])
        i += 1
    res.append(newInterval)
    
    # 3. Right of newInterval
    while i < n:
        res.append(intervals[i])
        i += 1
        
    return res
```

## 4. Non-overlapping Intervals (Erase Overlap)
**Goal**: Min removals to make rest non-overlapping.
**Similar to**: Activity Selection.
**Logic**: Sort by **END** time (greedy choice: finish earliest to leave room for others). If overlap, remove current (since previous finished earlier).

```python
def erase_overlap(intervals):
    # Sort by END time
    intervals.sort(key=lambda x: x[1])
    end = float('-inf')
    count = 0
    for s, e in intervals:
        if s >= end:
            end = e # No overlap, take it
        else:
            count += 1 # Overlap, remove it (conceptually)
    return count
```

## 5. Meeting Rooms II (Min Halls Required)
**Goal**: Find max number of concurrent meetings.
**Approaches**:
1.  **Min-Heap**: Sort by start. Heap stores **End Times** of active meetings.
    *   If `curr.start >= heap[0]`, room is free. Pop (reuse room). Push `curr.end`.
    *   Else, need new room. Push `curr.end`.
    *   Heap size is the answer.
2.  **Sweep Line (Chronological Ordering)**:
    *   Separate starts and ends. Sort both.
    *   Walk through. `start < end` -> `count += 1`. `end <= start` -> `count -= 1`.

```python
import heapq
def min_meeting_rooms(intervals):
    if not intervals: return 0
    intervals.sort(key=lambda x: x[0])
    
    # Min-heap stores end times of meetings in progress
    free_rooms = []
    heapq.heappush(free_rooms, intervals[0][1])
    
    for i in intervals[1:]:
        # If the earliest ending meeting is done before current starts
        if free_rooms[0] <= i[0]:
            heapq.heappop(free_rooms)
            
        heapq.heappush(free_rooms, i[1])
        
    return len(free_rooms)
```
