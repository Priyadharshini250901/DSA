# Distance Between Nodes of BST

**Problem.** Return the number of edges on the path between two values in a BST. The source gives no missing-key behavior; this assumes both keys exist.

**Approach.** Find their BST lowest common ancestor, then add the two downward search distances.

```csharp
public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public int Distance(TreeNode root, int a, int b)
    {
        int low = a < b ? a : b, high = a > b ? a : b;
        while (root.val < low || root.val > high)
            root = root.val < low ? root.right : root.left;
        return Depth(root, a) + Depth(root, b);
    }
    private int Depth(TreeNode n, int key)
    {
        int d = 0;
        while (n.val != key) { n = key < n.val ? n.left : n.right; d++; }
        return d;
    }
}
```

**Complexity:** `O(h)` time and `O(1)` extra space.
