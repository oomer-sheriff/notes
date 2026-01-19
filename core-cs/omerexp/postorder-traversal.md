pos order traversal in btree is which you visited both the child nodes before processing in the current node:

it is the most useful traversal,


`def dfs(node):`
	`if node :`
		`dfs(node.left)`
		`dfs(node.right)`
		`res.append(node)`
`return res`

it can be used in maximum path sum style problems as well , look into maximum path sum in leetcode


