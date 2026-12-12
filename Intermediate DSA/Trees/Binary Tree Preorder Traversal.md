# Binary Tree Preorder Traversal

**Problem.** Return the values of a binary tree in preorder: node, left subtree, right subtree.

**Approach.** Visit the current node before recursively traversing its children.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public IList<int> PreorderTraversal(TreeNode root)
    {
        var result = new List<int>(); Visit(root, result); return result;
    }
    private void Visit(TreeNode n, IList<int> r)
    {
        if (n == null) return;
        r.Add(n.val); Visit(n.left, r); Visit(n.right, r);
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
