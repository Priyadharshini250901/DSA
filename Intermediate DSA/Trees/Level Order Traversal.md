# Level Order Traversal

**Problem.** Return the values of a binary tree grouped by depth, from the root level downward.

**Approach.** Process a queue one level at a time.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public IList<IList<int>> LevelOrder(TreeNode root)
    {
        var result = new List<IList<int>>();
        if (root == null) return result;
        var q = new Queue<TreeNode>(); q.Enqueue(root);
        while (q.Count > 0)
        {
            int count = q.Count; var level = new List<int>();
            for (int i = 0; i < count; i++)
            {
                TreeNode n = q.Dequeue(); level.Add(n.val);
                if (n.left != null) q.Enqueue(n.left);
                if (n.right != null) q.Enqueue(n.right);
            }
            result.Add(level);
        }
        return result;
    }
}
```

**Complexity:** `O(n)` time and `O(w)` auxiliary space, where `w` is maximum tree width.
