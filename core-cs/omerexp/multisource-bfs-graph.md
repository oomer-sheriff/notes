multisource bfs is similar to normal bfs , but instead of one starting positions, there are multiple start positions that are pushed into the graph

Implementation template:

q=deque()
q.append(start,start2,...)

while q:
	for i in range(len(q)):
		node=q.popleft()
		if node and node not in visited:
			operation(node)
			visited.add(node)
			for nei in adj[node]:
				q.append(nei)
return res

look at problems like gate and walls, escape the fire for specific applications of multisource bfs
used for simulation style problems where fire at various points in a graph spread across the field etc


