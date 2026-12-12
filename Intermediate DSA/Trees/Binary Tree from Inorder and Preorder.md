# Binary Tree from Inorder and Preorder

**Problem.** Reconstruct a binary tree from its inorder and preorder traversals. The source provides no duplicate-value contract; values are assumed unique.

**Approach.** The next preorder value is the root; a value-to-index map splits the inorder traversal.

```csharp
using System;
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    private int pre;
    private int[] preorder;
    private Dictionary<int, int> positions;
    public TreeNode BuildTree(int[] preorder, int[] inorder)
    {
        if (preorder == null || inorder == null || preorder.Length != inorder.Length)
            throw new ArgumentException("Traversal arrays must have equal length.");
        this.preorder = preorder; pre = 0; positions = new Dictionary<int, int>();
        for (int i = 0; i < inorder.Length; i++) positions[inorder[i]] = i;
        return Build(inorder, 0, inorder.Length - 1);
    }
    private TreeNode Build(int[] ino, int lo, int hi)
    {
        if (lo > hi) return null;
        int value = preorder[pre++], mid = positions[value];
        var node = new TreeNode(value);
        node.left = Build(ino, lo, mid - 1); node.right = Build(ino, mid + 1, hi);
        return node;
    }
}
```

**Complexity:** `O(n)` time and `O(n)` auxiliary space.
