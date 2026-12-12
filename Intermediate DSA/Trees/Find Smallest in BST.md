# Find Smallest in BST

**Problem.** Return the minimum value in a non-empty binary search tree.

**Approach.** The minimum is found by following left children until none remains.

```csharp
using System;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public int FindSmallest(TreeNode root)
    {
        if (root == null) throw new ArgumentException("Tree must be non-empty.");
        while (root.left != null) root = root.left;
        return root.val;
    }
}
```

**Complexity:** `O(h)` time and `O(1)` extra space.
