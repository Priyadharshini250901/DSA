# Top View of Binary Tree

**Problem.** Return the first node encountered at each horizontal distance when viewing a binary tree from above.

**Approach.** Breadth-first traverse while tracking horizontal distance; the first value recorded at each distance is visible.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public IList<int> TopView(TreeNode root)
    {
        var result = new List<int>();
        if (root == null) return result;
        var first = new SortedDictionary<int, int>();
        var q = new Queue<(TreeNode Node, int Col)>(); q.Enqueue((root, 0));
        while (q.Count > 0)
        {
            var x = q.Dequeue();
            if (!first.ContainsKey(x.Col)) first[x.Col] = x.Node.val;
            if (x.Node.left != null) q.Enqueue((x.Node.left, x.Col - 1));
            if (x.Node.right != null) q.Enqueue((x.Node.right, x.Col + 1));
        }
        foreach (int value in first.Values) result.Add(value);
        return result;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space.
