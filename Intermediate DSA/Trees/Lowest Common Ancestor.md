# Least Common Ancestor

**Problem.** Find the lowest common ancestor of two nodes in a binary tree. The source gives no missing-node behavior; this standard version assumes both targets exist.

**Approach.** A node is the answer if it is one target or if its two subtrees contain the targets separately.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public TreeNode LowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q)
    {
        if (root == null || root == p || root == q) return root;
        TreeNode left = LowestCommonAncestor(root.left, p, q);
        TreeNode right = LowestCommonAncestor(root.right, p, q);
        return left != null && right != null ? root : left ?? right;
    }
}
```

**Complexity:** `O(n)` time and `O(h)` call-stack space.
