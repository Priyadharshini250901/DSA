# Maximum Sum Value

**Problem.** Given an array `A` and coefficients `B` and `C`, maximize `A[i] + B·A[j] + C·A[k]` subject to `i <= j <= k`. The source gives only the title; this common contract is assumed.

**Approach.** Maintain best values for the first term, first two terms, and all three terms while scanning left to right.

```csharp
using System;

public class Solution
{
    public long MaximumValue(int[] a, int b, int c)
    {
        if (a == null || a.Length == 0) throw new ArgumentException("Array must be non-empty.");
        long first = a[0], second = (long)b * a[0], third = second + (long)c * a[0];
        for (int i = 1; i < a.Length; i++)
        {
            long x = a[i];
            first = Math.Max(first, x);
            second = Math.Max(second, first + (long)b * x);
            third = Math.Max(third, second + (long)c * x);
        }
        return third;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` extra space.
