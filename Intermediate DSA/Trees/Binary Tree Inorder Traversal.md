# Binary Tree Inorder Traversal

**Problem.** Return the values of a binary tree in inorder: left subtree, node, right subtree. The source gives no constraints.

**Approach.** Recursively visit each node in the specified order.

```csharp
using System.Collections.Generic;

public class TreeNode
{
    public int val;
    public TreeNode left, right;
    public TreeNode(int value) { val = value; }
}

public class Solution
{
    public IList<int> InorderTraversal(TreeNode root)
    {
        var result = new List<int>();
        Visit(root, result);
        return result;
    }

    private void Visit(TreeNode node, IList<int> result)
    {
        if (node == null) return;
        Visit(node.left, result); result.Add(node.val); Visit(node.right, result);
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
