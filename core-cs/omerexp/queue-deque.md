queue is a FIFO data structure that works like as the name suggests queue

to implement a optimal queue in python , we utilize the deque from collections library

deque allows for these operations :

q.pop()
q.popleft() # removes from the starting of the queue

q. append(value) 
q.appendleft(value) # appends to the beginning of the queue

deque is also called as double ended queue 

deque is the backbone of many algorithms :
it enables:

- bfs
- dijkstras
- sliding window(optimal) style

bfs with deque example

q.append(startnode)

while q:
	for i in range(len(q)):
		node=q.popleft()
		res.append(node)
		for i in adj[node] :
			q.append(i)
return res

deque is very useful for optimal insertions and popping from ends of arrays
