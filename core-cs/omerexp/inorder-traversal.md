we first look at one of the childs, then current node, and then the other child in inorder
`def dfs(node):`
	`if node :`
		`dfs(node.left)`
		`res.append(node)`
		`dfs(node.right)`
`return res`

