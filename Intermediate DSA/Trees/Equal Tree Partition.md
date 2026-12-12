# Equal Tree Partition

**Problem.** Determine whether one edge can be removed so that the two resulting non-empty trees have equal sums. The source gives no constraints.

**Approach.** Compute all subtree sums; a non-root subtree equal to half the total is a valid cut.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public bool CheckEqualTree(TreeNode root)
    {
        if (root == null) return false;
        var sums = new List<long>();
        long total = Sum(root, sums);
        if (total % 2 != 0) return false;
        for (int i = 0; i < sums.Count - 1; i++)
            if (sums[i] == total / 2) return true;
        return false;
    }
    private long Sum(TreeNode n, List<long> sums)
    {
        if (n == null) return 0;
        long value = n.val + Sum(n.left, sums) + Sum(n.right, sums);
        sums.Add(value); return value;
    }
}
```

**Complexity:** `O(n)` time and `O(n)` space.
