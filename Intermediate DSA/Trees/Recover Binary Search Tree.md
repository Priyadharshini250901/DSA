# Recover Binary Search Tree

**Problem.** Two values in a BST have been swapped; restore the BST by swapping those values back without changing its structure.

**Approach.** Inorder traversal reveals one or two descending adjacent pairs; swap the first misplaced node with the last.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    private TreeNode previous, first, second;
    public void RecoverTree(TreeNode root)
    {
        previous = first = second = null;
        Visit(root);
        if (first != null && second != null) (first.val, second.val) = (second.val, first.val);
    }
    private void Visit(TreeNode n)
    {
        if (n == null) return;
        Visit(n.left);
        if (previous != null && previous.val > n.val)
        {
            if (first == null) first = previous;
            second = n;
        }
        previous = n; Visit(n.right);
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
