# Valid Binary Search Tree

**Problem.** Determine whether a binary tree satisfies the source's BST ordering: every left descendant is less than or equal to the node, and every right descendant is greater.

**Approach.** Carry exclusive lower and upper bounds down the tree.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public bool IsValidBST(TreeNode root) => Check(root, long.MinValue, long.MaxValue);
    private bool Check(TreeNode n, long low, long high)
    {
        if (n == null) return true;
        if (n.val <= low || n.val > high) return false;
        return Check(n.left, low, n.val) && Check(n.right, n.val, high);
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
