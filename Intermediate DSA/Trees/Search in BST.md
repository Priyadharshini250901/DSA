# Search in BST

**Problem.** Return whether a target value exists in a binary search tree. The source's BST rule is values at most the node on the left and greater values on the right.

**Approach.** Compare against the current node and follow only the possible subtree.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public bool SearchBST(TreeNode root, int target)
    {
        while (root != null)
        {
            if (root.val == target) return true;
            root = target < root.val ? root.left : root.right;
        }
        return false;
    }
}
```

**Complexity:** `O(h)` time and `O(1)` extra space.
