psuedo code for preorder on btrees

in preorder traversal we first look at the current nodes value before looking at the children nodes


`def dfs(node):`
	`if node :`
		`res.append(node)`
		`dfs(node.left)`
		`dfs(node.right)`
`return res`

pre order traversals can be used for searching binary trees for values

