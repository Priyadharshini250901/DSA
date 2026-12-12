# Deserialize Binary Tree

**Problem.** Reconstruct a tree from the serialization format used in [Serialize Binary Tree](Serialize%20Binary%20Tree.md): preorder values with `#` null markers separated by commas.

**Approach.** Consume one token per node; recursively build its left and right children.

```csharp
using System;

public class TreeNode { public int val; public TreeNode left, right; public TreeNode(int v) { val = v; } }
public class Solution
{
    private string[] tokens;
    private int index;
    public TreeNode Deserialize(string data)
    {
        if (data == null) throw new ArgumentNullException(nameof(data));
        tokens = data.Split(',', StringSplitOptions.RemoveEmptyEntries);
        index = 0;
        return Read();
    }
    private TreeNode Read()
    {
        if (index >= tokens.Length) throw new FormatException("Incomplete tree data.");
        string token = tokens[index++];
        if (token == "#") return null;
        var node = new TreeNode(int.Parse(token));
        node.left = Read(); node.right = Read();
        return node;
    }
}
```

**Complexity:** `O(n)` time and `O(n)` storage for the tokens; `O(h)` call-stack space.
