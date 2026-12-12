# Longest Subarray with Sum K

## Problem

Return the length of the longest contiguous subarray whose sum equals `k`. Values may be negative.

## Approach

Track prefix sums and remember the first index at which each sum occurs. If `sum-k` was seen, the range between that index and the current index sums to `k`.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public int longestSubarray(int[] a, long k) {
        Dictionary<long, int> firstIndex = new();
        firstIndex[0L] = -1;
        long sum = 0;
        int best = 0;
        for (int i = 0; i < a.Length; i++) {
            sum += a[i];
            if (firstIndex.TryGetValue(sum - k, out int start)) {
                best = Math.Max(best, i - start);
            }
            if (!firstIndex.ContainsKey(sum)) firstIndex[sum] = i;
        }
        return best;
    }
}
```

Time: `O(n)` average; space: `O(n)`.
