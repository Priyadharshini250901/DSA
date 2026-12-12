# Binary Tree Postorder Traversal

**Problem.** Return the values of a binary tree in postorder: left subtree, right subtree, node.

**Approach.** Recursively traverse both children before appending the current node.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public IList<int> PostorderTraversal(TreeNode root)
    {
        var result = new List<int>(); Visit(root, result); return result;
    }
    private void Visit(TreeNode n, IList<int> r)
    {
        if (n == null) return;
        Visit(n.left, r); Visit(n.right, r); r.Add(n.val);
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
