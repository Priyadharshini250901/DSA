# Morris Inorder Traversal

**Problem.** Return a binary tree's inorder traversal using constant auxiliary space, temporarily threading predecessor pointers and restoring them.

**Approach.** When a node has a left child, connect its inorder predecessor back to the node; remove that link on the second visit.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public IList<int> MorrisInorder(TreeNode root)
    {
        var result = new List<int>();
        TreeNode current = root;
        while (current != null)
        {
            if (current.left == null) { result.Add(current.val); current = current.right; }
            else
            {
                TreeNode pred = current.left;
                while (pred.right != null && pred.right != current) pred = pred.right;
                if (pred.right == null) { pred.right = current; current = current.left; }
                else { pred.right = null; result.Add(current.val); current = current.right; }
            }
        }
        return result;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` auxiliary space, excluding the returned traversal.
