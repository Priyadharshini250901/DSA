# Split Array Largest Sum

**Problem.** Split a non-negative integer array into exactly `m` non-empty contiguous parts so the largest part sum is minimized. The source gives no constraints; this standard contract is assumed.

**Approach.** Binary-search the maximum allowed part sum; greedily count parts needed under that limit.

```csharp
using System;

public class Solution
{
    public long SplitArray(int[] values, int m)
    {
        if (values == null || m <= 0 || m > values.Length) throw new ArgumentException();
        long low = 0, high = 0;
        foreach (int x in values) { if (x < 0) throw new ArgumentException("Values must be non-negative."); low = Math.Max(low, x); high += x; }
        while (low < high)
        {
            long mid = low + (high - low) / 2;
            int parts = 1; long sum = 0;
            foreach (int x in values)
            {
                if (sum + x > mid) { parts++; sum = 0; }
                sum += x;
            }
            if (parts <= m) high = mid; else low = mid + 1;
        }
        return low;
    }
}
```

**Complexity:** `O(n log(sum(values)))` time and `O(1)` space.
