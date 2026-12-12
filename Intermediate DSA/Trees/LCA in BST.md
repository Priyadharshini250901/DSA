# LCA in BST

**Problem.** Find the lowest common ancestor of two values in a BST. The source gives no missing-value behavior; this standard version assumes both values occur in the tree.

**Approach.** The ancestor is the first node whose value lies between the two target values.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public TreeNode LowestCommonAncestor(TreeNode root, int a, int b)
    {
        int low = a < b ? a : b, high = a > b ? a : b;
        while (root != null)
        {
            if (root.val < low) root = root.right;
            else if (root.val > high) root = root.left;
            else return root;
        }
        return null;
    }
}
```

**Complexity:** `O(h)` time and `O(1)` extra space.
