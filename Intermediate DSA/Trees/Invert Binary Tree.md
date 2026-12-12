# Invert the Binary Tree

**Problem.** Swap the left and right children at every node and return the root.

**Approach.** Recursively invert each child, then exchange the child references.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public TreeNode InvertTree(TreeNode root)
    {
        if (root == null) return null;
        TreeNode left = root.left;
        root.left = InvertTree(root.right);
        root.right = InvertTree(left);
        return root;
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
