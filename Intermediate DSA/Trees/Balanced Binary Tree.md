# Balanced Binary Tree

**Problem.** Determine whether every node's left and right subtree heights differ by at most one.

**Approach.** Return subtree height, or `-1` as soon as an unbalanced subtree is found.

```csharp
using System;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public bool IsBalanced(TreeNode root) => Height(root) >= 0;
    private int Height(TreeNode n)
    {
        if (n == null) return 0;
        int left = Height(n.left); if (left < 0) return -1;
        int right = Height(n.right); if (right < 0 || Math.Abs(left - right) > 1) return -1;
        return 1 + Math.Max(left, right);
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
