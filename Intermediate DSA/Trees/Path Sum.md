# Path Sum

**Problem.** Determine whether a root-to-leaf path has values summing to `target`. A leaf must be the endpoint.

**Approach.** Subtract each visited value from the remaining sum and test leaves.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public bool HasPathSum(TreeNode root, int target)
    {
        if (root == null) return false;
        if (root.left == null && root.right == null) return root.val == target;
        return HasPathSum(root.left, target - root.val) || HasPathSum(root.right, target - root.val);
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
