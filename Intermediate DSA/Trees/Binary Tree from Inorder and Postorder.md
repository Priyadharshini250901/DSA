# Binary Tree from Inorder and Postorder

**Problem.** Reconstruct a binary tree from its inorder and postorder traversals. Values are assumed unique because the source gives no duplicate contract.

**Approach.** Read postorder backwards; each root splits the inorder range, with the right subtree built first.

```csharp
using System;
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    private int post;
    private int[] postorder;
    private Dictionary<int, int> positions;
    public TreeNode BuildTree(int[] inorder, int[] postorder)
    {
        if (inorder == null || postorder == null || inorder.Length != postorder.Length)
            throw new ArgumentException("Traversal arrays must have equal length.");
        this.postorder = postorder; post = postorder.Length - 1; positions = new Dictionary<int, int>();
        for (int i = 0; i < inorder.Length; i++) positions[inorder[i]] = i;
        return Build(0, inorder.Length - 1);
    }
    private TreeNode Build(int lo, int hi)
    {
        if (lo > hi) return null;
        int value = postorder[post--], mid = positions[value];
        var node = new TreeNode(value);
        node.right = Build(mid + 1, hi); node.left = Build(lo, mid - 1);
        return node;
    }
}
```

**Complexity:** `O(n)` time and `O(n)` auxiliary space.
