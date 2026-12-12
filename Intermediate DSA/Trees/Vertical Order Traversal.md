# Vertical Order Traversal

**Problem.** Return nodes grouped by vertical column, ordered from leftmost column to rightmost and top to bottom. Nodes sharing a row and column are ordered by value; the source gives only the title, so this standard contract is assumed.

**Approach.** Breadth-first traverse with a column coordinate and store values in a sorted map of sorted coordinates.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public IList<IList<int>> VerticalTraversal(TreeNode root)
    {
        var result = new List<IList<int>>();
        if (root == null) return result;
        var map = new SortedDictionary<int, SortedDictionary<int, List<int>>>();
        var q = new Queue<(TreeNode Node, int Row, int Col)>(); q.Enqueue((root, 0, 0));
        while (q.Count > 0)
        {
            var x = q.Dequeue();
            if (!map.ContainsKey(x.Col)) map[x.Col] = new SortedDictionary<int, List<int>>();
            if (!map[x.Col].ContainsKey(x.Row)) map[x.Col][x.Row] = new List<int>();
            map[x.Col][x.Row].Add(x.Node.val);
            if (x.Node.left != null) q.Enqueue((x.Node.left, x.Row + 1, x.Col - 1));
            if (x.Node.right != null) q.Enqueue((x.Node.right, x.Row + 1, x.Col + 1));
        }
        foreach (var column in map.Values)
        {
            var values = new List<int>();
            foreach (var row in column.Values) { row.Sort(); values.AddRange(row); }
            result.Add(values);
        }
        return result;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space.
