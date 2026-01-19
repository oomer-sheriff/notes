# `Definition for a binary tree node`
`class TreeNode:`
    `def __init__(self, val):`
        `self.val = val`
        `self.left = None`
        `self.right = None`


# `------------------------------`
# `BUILD TREE from preorder + inorder`
# `------------------------------`
`def buildTree(preorder, inorder):`
    `if not preorder or not inorder:`
        `return None`

    `# Map each value to its index in inorder for O(1) lookups`
    `inorder_index_map = {val: idx for idx, val in enumerate(inorder)}`
    `preorder_index = 0`

    `def array_to_tree(left, right):`
        `nonlocal preorder_index`
        `if left > right:`
            `return None`

        `root_val = preorder[preorder_index]`
        `preorder_index += 1`
        `root = TreeNode(root_val)`

        `# Build left and right subtrees`
        `root.left = array_to_tree(left, inorder_index_map[root_val] - 1)`
        `root.right = array_to_tree(inorder_index_map[root_val] + 1, right)`
        `return root`

    `return array_to_tree(0, len(inorder) - 1)`


# `------------------------------`
# `SERIALIZE TREE into preorder + inorder`
# `------------------------------`
`def serialize_preorder(root):`
    `"""Return preorder traversal as a list."""`
    `result = []`
    `def dfs(node):`
        `if not node:`
            `return`
        `result.append(node.val)`
        `dfs(node.left)`
        `dfs(node.right)`
    `dfs(root)`
    `return result`


`def serialize_inorder(root):`
    `"""Return inorder traversal as a list."""`
    `result = []`
    `def dfs(node):`
        `if not node:`
            `return`
        `dfs(node.left)`
        `result.append(node.val)`
        `dfs(node.right)`
    `dfs(root)`
    `return result`


# `------------------------------`
# `Example Usage`
# `------------------------------`
`if __name__ == "__main__":`
    `preorder = [3, 9, 20, 15, 7]`
    `inorder = [9, 3, 15, 20, 7]`

    `# Build the tree`
    `root = buildTree(preorder, inorder)`

    `# Serialize back`
    `print("Preorder:", serialize_preorder(root))  # [3, 9, 20, 15, 7]`
    `print("Inorder:", serialize_inorder(root))    # [9, 3, 15, 20, 7]`


look at serialize binary tree on leetcode for more details, but this is more or less the same thing
