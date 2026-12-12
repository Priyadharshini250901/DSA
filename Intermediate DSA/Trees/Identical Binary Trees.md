# Identical Binary Trees

**Problem.** Determine whether two binary trees have the same structure and equal values at corresponding nodes.

**Approach.** Recursively compare node values and both pairs of children.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public bool IsSameTree(TreeNode a, TreeNode b)
    {
        if (a == null || b == null) return a == b;
        return a.val == b.val && IsSameTree(a.left, b.left) && IsSameTree(a.right, b.right);
    }
}
```

**Complexity:** `O(n)` time for corresponding nodes and `O(h)` call-stack space.
