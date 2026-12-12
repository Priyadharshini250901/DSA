# First Index Using Recursion

**Problem.** Return the first index of a target in an array, or `-1` if it is absent. The source gives no constraints.

**Approach.** Check the current index before recursing.

```csharp
using System;

public class Solution
{
    public int FirstIndex(int[] values, int target) =>
        Find(values ?? throw new ArgumentNullException(nameof(values)), target, 0);

    private int Find(int[] a, int target, int i)
    {
        if (i == a.Length) return -1;
        return a[i] == target ? i : Find(a, target, i + 1);
    }
}
```

**Complexity:** `O(n)` time and `O(n)` call-stack space.
