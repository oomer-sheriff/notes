minimum spanning tree or MST in short is a connected graph that is derived from a larger graph and it represents the fuly conncted and shortest possible graph with weights


kruskals algorithm is used to find the mst in a graph

disjoint set union is a prerequisite to kruskals algorithm as its needed to figure which part of a graph belongs to which subgraph


here is general algorithm for mst

sort the edges list according to weight:
keep adding the edges but before that make sure they dont share the same parent, 

if they share same parent , skip that edge:
else add that edge and connect the two nodes through union

continue until exactly n-1 edges are used and stop

class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        # Path compression
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        # Union by rank
        xr, yr = self.find(x), self.find(y)
        if xr == yr:
            return False  # already in same set
        if self.rank[xr] < self.rank[yr]:
            self.parent[xr] = yr
        elif self.rank[xr] > self.rank[yr]:
            self.parent[yr] = xr
        else:
            self.parent[yr] = xr
            self.rank[xr] += 1
        return True


`def kruskal(n, edges):`
    `"""`
    `n: number of vertices`
    `edges: list of (u, v, w)`
    `returns: (total_weight, mst_edges)`
    `"""`
    `# Sort edges by weight`
    `edges.sort(key=lambda x: x[2])`
    `dsu = DSU(n)`
    `mst_weight = 0`
    `mst_edges = []`

    `for u, v, w in edges:`
        `if dsu.union(u, v):  # if u,v are in different sets`
            `mst_weight += w`
            `mst_edges.append((u, v, w))`

    `return mst_weight, mst_edges`

kruskals algorithm and disjoint union set is very useful in alot of problems
