# Check BST with One Child

**Problem.** Given a preorder traversal of a BST, determine whether the BST could have exactly one child for every internal node. The source provides only the title; this common preorder interpretation is assumed.

**Approach.** For each adjacent pair, the next key must remain between the current key and the last valid ancestor bound.

```csharp
using System;

public class Solution
{
    public bool HasOnlyOneChild(int[] preorder)
    {
        if (preorder == null) throw new ArgumentNullException(nameof(preorder));
        if (preorder.Length < 2) return true;
        int min = Math.Min(preorder[^1], preorder[^2]);
        int max = Math.Max(preorder[^1], preorder[^2]);
        for (int i = preorder.Length - 3; i >= 0; i--)
        {
            int x = preorder[i];
            if (x < min) min = x;
            else if (x > max) max = x;
            else return false;
        }
        return true;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` extra space.
