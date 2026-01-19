dijkstras algorithm is an algorithm used to find the shortest path length to all nodes from a starting node,

dijkstras algorithm works with cycles, but cannot work with negative cycles:


heap is used to implement dijstras algorithm
general strategy for dijstras algorithm is:

adj={}
for u,v,w in edges:
	adj[u].append([w,v])
heap=[]
heapq.heappush([0,start])
dist={}
for i in range(nodes):
	dist[node]=inf
dist[start]=0
while heap:
	node,w=heapq.pop(heap)
	for w2,nei in adj[node]:
		if w+w2 < dist[nei]:
			dist[nei]=w+w2
			heapq.heappush([w+w2,nei])
return dist

import heapq
from collections import defaultdict

def dijkstra(edges, start, n):
    adj = defaultdict(list)
    for u, v, w in edges:
        adj[u].append((w, v))
    
    dist = {i: float('inf') for i in range(n)}
    dist[start] = 0
    
    heap = [(0, start)]
    
    while heap:
        d, node = heapq.heappop(heap)
        if d > dist[node]:
            continue
        for w, nei in adj[node]:
            if d + w < dist[nei]:
                dist[nei] = d + w
                heapq.heappush(heap, (dist[nei], nei))
    
    return dist


