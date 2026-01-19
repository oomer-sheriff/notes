bellman ford is also a shortest path algorithm, but the main difference between bellman ford and dijstras is, bellman ford can detect negative cycles or edges, but dijstras cannot


implementation of bellman-ford:

dist=[inf] xlen(n)
dist[start]=0
for i in range(len(edges)):

	for u,v,w in edges:
		if dist[u]!= inf and dist[v]>dist[u]+w:
			dist[v]=dist[u]+w
for u,v,w in edges:
	if dist[u]!= inf and dist[v]>dist[u]+w:
		return (negative cycle detected)
else:
return dist
		




