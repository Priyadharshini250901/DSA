# Kth Smallest Element in BST

**Problem.** Return the `k`th smallest value in a BST. The source gives no invalid-`k` behavior; this implementation throws if `k` is out of range.

**Approach.** Inorder traversal visits values in increasing order; stop at the kth visit.

```csharp
using System;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    private int remaining, answer;
    public int KthSmallest(TreeNode root, int k)
    {
        remaining = k;
        if (k <= 0 || !Visit(root)) throw new ArgumentOutOfRangeException(nameof(k));
        return answer;
    }
    private bool Visit(TreeNode n)
    {
        if (n == null) return false;
        if (Visit(n.left)) return true;
        if (--remaining == 0) { answer = n.val; return true; }
        return Visit(n.right);
    }
}
```

**Complexity:** `O(h+k)` time and `O(h)` call-stack space.
