# Last Index Using Recursion

**Problem.** Return the last index of a target in an array, or `-1` if it is absent. The source gives no constraints.

**Approach.** Search the suffix first; only use the current index if no later match exists.

```csharp
using System;

public class Solution
{
    public int LastIndex(int[] values, int target) =>
        Find(values ?? throw new ArgumentNullException(nameof(values)), target, 0);

    private int Find(int[] a, int target, int i)
    {
        if (i == a.Length) return -1;
        int later = Find(a, target, i + 1);
        return later != -1 ? later : (a[i] == target ? i : -1);
    }
}
```

**Complexity:** `O(n)` time and `O(n)` call-stack space.
