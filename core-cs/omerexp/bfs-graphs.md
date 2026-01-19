bfs or breadth first search in graph is a agorithm thats used to search a graph level by level, it is mainly implemented iteratively through the use of queue

(deque in python std library)

implementation template:

q=deque()
q.append(start)

while q:
	for i in range(len(q)):
		node=q.popleft()
		if node and node not in visited:
			res.append(node)
			visited.add(node)
			for nei in adj[node]:
				q.append(nei)
return res


bfs is a very crucial algorithm in solving many shortest path style dsa problems,, for shortest path with weights, look at [[dijkstras_algorithm]]


