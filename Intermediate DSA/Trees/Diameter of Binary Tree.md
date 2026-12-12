# Diameter of Binary Tree

**Problem.** Return the maximum number of edges on any path between two nodes in a binary tree.

**Approach.** At each node, combine its left and right subtree heights while computing height bottom-up.

```csharp
using System;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public int DiameterOfBinaryTree(TreeNode root)
    {
        int diameter = 0; Height(root, ref diameter); return diameter;
    }
    private int Height(TreeNode n, ref int diameter)
    {
        if (n == null) return 0;
        int l = Height(n.left, ref diameter), r = Height(n.right, ref diameter);
        diameter = Math.Max(diameter, l + r);
        return 1 + Math.Max(l, r);
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
