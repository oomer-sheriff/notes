level order traversal visits and keeps track of every level visited ,

	this works using the same bfs algorithm but uses a forloop before accessing the elements of q

`while q:`
	`for i in range(len(q)):`
		 `node=q.popleft()`
		 `if node:`
			 `res.append(node.val)`
			 `q.append(node.left)`
			 `q.append(node.right)`
`return res`


used to solve problems like sided views, height of btree etc





