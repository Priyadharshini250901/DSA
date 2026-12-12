# Maximum of an Array Using Recursion

**Problem.** Return the maximum element of a non-empty integer array. The source gives no constraints; empty input is rejected.

**Approach.** Compute the maximum of the suffix, then compare it with the current element.

```csharp
using System;

public class Solution
{
    public int MaxOfArray(int[] values)
    {
        if (values == null || values.Length == 0)
            throw new ArgumentException("A non-empty array is required.", nameof(values));
        return MaxFrom(values, 0);
    }

    private int MaxFrom(int[] a, int i)
    {
        if (i == a.Length - 1) return a[i];
        return Math.Max(a[i], MaxFrom(a, i + 1));
    }
}
```

**Complexity:** `O(n)` time and `O(n)` call-stack space.
