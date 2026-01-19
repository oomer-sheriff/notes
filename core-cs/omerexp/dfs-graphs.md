dfs or depth first search in a graph is used to traverse a graph in the classic dfs style backtracking approach,

iterative dfs is done using stack , dfs is recursive in nature so leveraging the function call stack is very effective for dfs 


example for dfs traversal of graph

adj={node:[neighbours],...}
res=[]
def dfs(node):
	if node:
		if node in visited:
			return
		visited.add(node)
		res.append(node)
		for nei in adj[node]:
			dfs(nei)
return res


this is for pre order traversal

is useful for traversal where acculumation occurs, and dfs is a prerequisite for dynamic programming style problems, as we reuse state calculations


dfs is literally the backbone of top down dp, it defines state transitions, termination conditions etc

please revise bru


