# Find Largest in BST

**Problem.** Return the maximum value in a non-empty binary search tree.

**Approach.** The maximum is found by following right children until none remains.

```csharp
using System;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public int FindLargest(TreeNode root)
    {
        if (root == null) throw new ArgumentException("Tree must be non-empty.");
        while (root.right != null) root = root.right;
        return root.val;
    }
}
```

**Complexity:** `O(h)` time and `O(1)` extra space.
