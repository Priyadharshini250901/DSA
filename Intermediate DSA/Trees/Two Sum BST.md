# Two Sum BST

**Problem.** Determine whether two distinct nodes in a BST have values summing to `target`. The source gives no constraints.

**Approach.** Traverse the tree while a hash set tracks values already seen.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public bool FindTarget(TreeNode root, int target)
    {
        var seen = new HashSet<long>();
        return Visit(root, target, seen);
    }
    private bool Visit(TreeNode n, int target, HashSet<long> seen)
    {
        if (n == null) return false;
        if (seen.Contains((long)target - n.val)) return true;
        seen.Add(n.val);
        return Visit(n.left, target, seen) || Visit(n.right, target, seen);
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
