bfs or breadth first search is a tree/graph traversal algorithm thats used to traverse a graph level by level, 

unlike dfs it doesnt use backtracking but it searches the whole tree level by level until the the goal is achieved

it uses a queue : achieved using deque in python

breadth first search is also called as level order traversal

while q:
	for i in range(len(q)):
		 node=q.popleft()
		 if node:
			 res.append(node.val)
			 q.append(node.left)
			 q.append(node.right)
return res


bfs is used in alot of problems, look at leetcode bfs problems for example:
- like side view
- level order view
- etc