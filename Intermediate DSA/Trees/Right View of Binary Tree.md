# Right View of Binary Tree

**Problem.** Return the rightmost node visible at each depth when viewing a binary tree from the right.

**Approach.** Breadth-first traverse levels and record the last value in each level.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public IList<int> RightView(TreeNode root)
    {
        var result = new List<int>();
        if (root == null) return result;
        var q = new Queue<TreeNode>(); q.Enqueue(root);
        while (q.Count > 0)
        {
            int count = q.Count;
            for (int i = 0; i < count; i++)
            {
                TreeNode n = q.Dequeue();
                if (i == count - 1) result.Add(n.val);
                if (n.left != null) q.Enqueue(n.left);
                if (n.right != null) q.Enqueue(n.right);
            }
        }
        return result;
    }
}
```

**Complexity:** `O(n)` time and `O(w)` auxiliary space.
