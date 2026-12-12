# Insert into BST

**Problem.** Insert a value into a binary search tree and return the resulting root. The source defines values less than or equal to a node in its left subtree and greater values in its right subtree.

**Approach.** Follow the BST search path until an empty child position is found.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public TreeNode InsertIntoBST(TreeNode root, int value)
    {
        if (root == null) return new TreeNode(value);
        if (value <= root.val) root.left = InsertIntoBST(root.left, value);
        else root.right = InsertIntoBST(root.right, value);
        return root;
    }
}
```

**Complexity:** `O(h)` time and `O(h)` call-stack space.
