# `Definition for a binary tree node.`
`class TreeNode:`
    `def __init__(self, val):`
        `self.val = val`
        `self.left = None`
        `self.right = None`


`def buildTree(preorder, inorder):`
    `"""`
    `Build a binary tree from preorder and inorder traversal.`
    `:param preorder: List[int]`
    `:param inorder: List[int]`
    `:return: TreeNode (root)`
    `"""`
    `if not preorder or not inorder:`
        `return None`

    # Dictionary to store inorder indices for fast lookup
    inorder_index_map = {val: idx for idx, val in enumerate(inorder)}

    # Index pointer for preorder list
    preorder_index = 0

    def array_to_tree(left, right):
        nonlocal preorder_index
        # Base case: no elements to construct subtrees
        if left > right:
            return None

        # Pick current node from preorder traversal
        root_val = preorder[preorder_index]
        preorder_index += 1
        root = TreeNode(root_val)

        # Build left and right subtrees
        root.left = array_to_tree(left, inorder_index_map[root_val] - 1)
        root.right = array_to_tree(inorder_index_map[root_val] + 1, right)

        return root

    return array_to_tree(0, len(inorder) - 1)


thus this is how to build a binary tree if the inorder traversal and preorder traversal is given
