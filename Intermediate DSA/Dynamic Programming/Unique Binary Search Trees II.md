# Unique Binary Search Trees II

**Problem.** Generate all structurally unique BSTs containing values `1` through `n`. The source also refers to Catalan numbers; this implements generation rather than only counting.

**Approach.** Choose each value as root and combine every left and right tree formed by the corresponding value ranges.

```csharp
using System.Collections.Generic;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    public IList<TreeNode> GenerateTrees(int n) => n == 0
        ? new List<TreeNode>() : Build(1, n);

    private List<TreeNode> Build(int low, int high)
    {
        var result = new List<TreeNode>();
        if (low > high) { result.Add(null); return result; }
        for (int root = low; root <= high; root++)
            foreach (var left in Build(low, root - 1))
                foreach (var right in Build(root + 1, high))
                    result.Add(new TreeNode(root) { left = Clone(left), right = Clone(right) });
        return result;
    }
    private TreeNode Clone(TreeNode node)
    {
        if (node == null) return null;
        return new TreeNode(node.val) { left = Clone(node.left), right = Clone(node.right) };
    }
}
```

**Complexity:** `O(Cn · n)` time and output space, where `Cn` is the nth Catalan number.
