# Serialize Binary Tree

**Problem.** Convert a binary tree to a string representation that preserves its structure and values, including null children. The source gives no wire format; this solution uses preorder values with `#` null markers and commas.

**Approach.** Recursively write each node followed by its left and right subtrees.

```csharp
using System.Text;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public string Serialize(TreeNode root)
    {
        var b = new StringBuilder(); Write(root, b); return b.ToString();
    }
    private void Write(TreeNode n, StringBuilder b)
    {
        if (n == null) { b.Append("#,"); return; }
        b.Append(n.val).Append(','); Write(n.left, b); Write(n.right, b);
    }
}
```

**Complexity:** `O(n)` time and `O(n)` output space; recursion uses `O(h)` stack space.
