# Sum Binary Tree or Not

**Problem.** Determine whether each non-leaf node in a binary tree equals the sum of all values in its left and right subtrees. Leaves are considered valid.

**Approach.** Return each subtree's sum and validity together to avoid repeated traversal.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public bool IsSumTree(TreeNode root) => Check(root).Valid;
    private (bool Valid, long Sum) Check(TreeNode n)
    {
        if (n == null) return (true, 0);
        if (n.left == null && n.right == null) return (true, n.val);
        var l = Check(n.left); var r = Check(n.right);
        return (l.Valid && r.Valid && n.val == l.Sum + r.Sum, l.Sum + r.Sum + n.val);
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
