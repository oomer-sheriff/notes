kahns algorithm is an algorithm used to perform topological sort in a directed acyclic graph

the algorithm goes as follows:

count all indegrees for all nodes in a graph

add ones with indegree=0 to a queue

now explore its neighbours and reduce indegree of neighnours by one and add them to queue if their indegree is 0 after reduction

continue until all nodes are visited

implementation

indegree={ n:0 for n in range(n)}
adj={}

for u,v in edges:
	indegree[v] = indegree.get(v,0)+1
	adj[u].append(v)
q=deque()

for key,val in indegree.items():
	if val== 0:
		q.append(val)
visited=set()

while q:
	node=q.popleft()
	if node and  node not in visited:
		visited.add(node)
		process(node)
		for nei in adj[node] :
			indegree[nei] -=1:
			if indegree[nei]	<=0:
				q.append(nei)
return process


