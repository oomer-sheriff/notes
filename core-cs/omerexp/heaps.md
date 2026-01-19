heaps are tree data structures that are used to insert and retrieve values from the heap in logn time

we always retrieve the smallest value from the heap when we heappop from the heap

heap in python is implemented through heapq library which is a standard library

heap operations:

heapq.heappop(heap) # pops the smallest value from the heap

heapq.heapify(heap) # converts a list into a heap

heapq.heappush(heap,val) # pushes a new val into the heap


heap works as a priority queue

use cases, ::
- heap can be used in greedy algorithms if applicable (Look at IPO in leetcode)
- heaps are used in dijstras algorithm to find the next largest path that needs optimization

if applicable , one can also use SortedContainers' SortedList module which implements a very fast and optimal bst, used to find median and get anything from the sorted list, 

bisect module is very useful with this for finding insertion points of sorted lists

from sortedcontainers import SortedList

sl=SortedList()
sl.add(val)
sl.remove(val)

sl.bisect_left(val) # returns insertion point

