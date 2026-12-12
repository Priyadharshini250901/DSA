# Count Pair Difference

**Problem.** Count index pairs `i < j` whose values differ by exactly `k`. The source gives no duplicate or sign convention; this implementation counts absolute difference and assumes `k >= 0`.

**Approach.** For each element, count prior values at `x-k` and `x+k`; for `k=0`, count equal-value pairs once.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long CountPairsWithDifference(int[] values, int k)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        if (k < 0) throw new ArgumentOutOfRangeException(nameof(k));
        var freq = new Dictionary<long, int>();
        long answer = 0;
        foreach (int x in values)
        {
            long value = x;
            if (k == 0) answer += freq.TryGetValue(value, out int same) ? same : 0;
            else
            {
                if (freq.TryGetValue(value - k, out int lower)) answer += lower;
                if (freq.TryGetValue(value + k, out int upper)) answer += upper;
            }
            freq[value] = freq.TryGetValue(value, out int old) ? old + 1 : 1;
        }
        return answer;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
