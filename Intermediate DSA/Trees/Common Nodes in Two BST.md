# Common Nodes in Two BST

**Problem.** Return the sum of values present in both BSTs. The source provides no duplicate or overflow contract; this implementation assumes unique node values and uses a `long` sum.

**Approach.** Store one tree's values in a hash set, then traverse the other and add matches.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public long CommonNodeSum(TreeNode a, TreeNode b)
    {
        var values = new HashSet<int>(); Collect(a, values);
        long sum = 0; AddMatches(b, values, ref sum); return sum;
    }
    private void Collect(TreeNode n, HashSet<int> s)
    {
        if (n == null) return;
        s.Add(n.val); Collect(n.left, s); Collect(n.right, s);
    }
    private void AddMatches(TreeNode n, HashSet<int> s, ref long sum)
    {
        if (n == null) return;
        if (s.Contains(n.val)) sum += n.val;
        AddMatches(n.left, s, ref sum); AddMatches(n.right, s, ref sum);
    }
}
```

**Complexity:** `O(n+m)` expected time and `O(n)` extra space.
