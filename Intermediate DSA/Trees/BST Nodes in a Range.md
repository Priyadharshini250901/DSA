# BST Nodes in a Range

**Problem.** Return the number of nodes whose values lie inclusively between `low` and `high` in a BST.

**Approach.** Count an in-range node and prune subtrees that cannot contain values in the interval.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public int RangeCount(TreeNode root, int low, int high)
    {
        if (root == null || low > high) return 0;
        int count = root.val >= low && root.val <= high ? 1 : 0;
        if (root.val >= low) count += RangeCount(root.left, low, high);
        if (root.val <= high) count += RangeCount(root.right, low, high);
        return count;
    }
}
```

**Complexity:** `O(n)` worst-case time and `O(h)` call-stack space.
