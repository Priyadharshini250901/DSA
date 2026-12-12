# Delete a Node in BST

**Problem.** Remove a key from a BST and return the resulting root; a missing key leaves the tree unchanged.

**Approach.** Reconnect a sole child directly; with two children, replace the node by its inorder successor and delete that successor.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public TreeNode DeleteNode(TreeNode root, int key)
    {
        if (root == null) return null;
        if (key < root.val) root.left = DeleteNode(root.left, key);
        else if (key > root.val) root.right = DeleteNode(root.right, key);
        else
        {
            if (root.left == null) return root.right;
            if (root.right == null) return root.left;
            TreeNode successor = root.right;
            while (successor.left != null) successor = successor.left;
            root.val = successor.val;
            root.right = DeleteNode(root.right, successor.val);
        }
        return root;
    }
}
```

**Complexity:** `O(h)` time and `O(h)` call-stack space.
