# Flatten Binary Tree to Linked List

**Problem.** Modify a binary tree in place into a right-skewed list following preorder; every left pointer must be null.

**Approach.** Recursively flatten both subtrees, then attach the original right subtree after the rightmost node of the flattened left subtree.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public void Flatten(TreeNode root)
    {
        if (root == null) return;
        Flatten(root.left); Flatten(root.right);
        TreeNode right = root.right;
        root.right = root.left; root.left = null;
        TreeNode tail = root;
        while (tail.right != null) tail = tail.right;
        tail.right = right;
    }
}
```

**Complexity:** `O(n²)` worst-case time with tail scans and `O(h)` call-stack space.
