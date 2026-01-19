dfs or depth first search is a tree/graph traversal algorithm that explores a path until its exhausted, it goes deep down a path until it finds the solution and backtracks if it fails


psuedo code for dfs on btrees

def dfs(node):
	if node :
		res.append(node)
		dfs(node.left)
		dfs(node.right)
return res

look in detail for various types of traversals in btrees

