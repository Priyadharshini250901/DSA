# Sorted Array to Balanced BST

**Problem.** Construct a height-balanced binary search tree from a sorted integer array of distinct values. Distinct values are assumed because the source gives no duplicate rule.

**Approach.** Recursively select each range's midpoint as its root.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public TreeNode SortedArrayToBST(int[] values) => Build(values, 0, values.Length - 1);
    private TreeNode Build(int[] a, int lo, int hi)
    {
        if (lo > hi) return null;
        int mid = lo + (hi - lo) / 2;
        var node = new TreeNode(a[mid]);
        node.left = Build(a, lo, mid - 1); node.right = Build(a, mid + 1, hi);
        return node;
    }
}
```

**Complexity:** `O(n)` time and `O(log n)` call-stack space for a balanced result.
