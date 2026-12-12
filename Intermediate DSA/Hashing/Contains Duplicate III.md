# Contains Duplicate III

**Problem.** Determine whether two values at indices at most `k` apart differ by at most `t`.

**Approach.** Maintain a sliding window of `k` values in ordered buckets of width `t+1`; neighboring buckets contain possible matches.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public bool ContainsNearbyAlmostDuplicate(int[] values, int k, int t)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        if (k <= 0 || t < 0) return false;
        long width = (long)t + 1;
        var buckets = new Dictionary<long, long>();
        for (int i = 0; i < values.Length; i++)
        {
            long x = values[i], id = FloorDiv(x, width);
            if (buckets.ContainsKey(id)) return true;
            if (buckets.TryGetValue(id - 1, out long left) && x - left <= t) return true;
            if (buckets.TryGetValue(id + 1, out long right) && right - x <= t) return true;
            buckets[id] = x;
            if (i >= k) buckets.Remove(FloorDiv(values[i - k], width));
        }
        return false;
    }
    private long FloorDiv(long x, long width) => x >= 0 ? x / width : ((x + 1) / width) - 1;
}
```

**Complexity:** `O(n)` expected time and `O(min(n,k))` space.
