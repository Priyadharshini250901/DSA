# Subset Sum Equal to K

**Problem.** Determine whether any subset of the input integers sums to `k`. The source gives no constraints; each array element may be used at most once.

**Approach.** Recursively include or exclude each element, stopping when the remaining target reaches zero.

```csharp
using System;

public class Solution
{
    public bool SubsetSum(int[] values, int k)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        return Search(values, 0, k);
    }

    private bool Search(int[] a, int i, int remaining)
    {
        if (remaining == 0) return true;
        if (i == a.Length) return false;
        return Search(a, i + 1, remaining - a[i]) || Search(a, i + 1, remaining);
    }
}
```

**Complexity:** `O(2^n)` time and `O(n)` call-stack space.
