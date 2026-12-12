# Count Subarrays with Zero Sum

**Problem.** Count all non-empty contiguous subarrays whose sum is zero. This is distinct from the existing “Longest Subarray with Zero Sum” solution.

**Approach.** Equal prefix sums delimit zero-sum subarrays; accumulate how many times each prefix sum has appeared.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long CountZeroSumSubarrays(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var counts = new Dictionary<long, long> { [0] = 1 };
        long sum = 0, answer = 0;
        foreach (int x in values)
        {
            sum += x;
            if (counts.TryGetValue(sum, out long seen)) answer += seen;
            counts[sum] = seen + 1;
        }
        return answer;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
