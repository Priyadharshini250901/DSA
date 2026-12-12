# Largest Subarray with Sum Zero

## Problem

Return the length of the longest contiguous subarray whose sum is zero.

## Approach

Repeated prefix sums delimit zero-sum ranges. Store the first index of each prefix sum.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public int largestZeroSumSubarray(int[] a) {
        Dictionary<long, int> firstIndex = new();
        firstIndex[0L] = -1;
        long sum = 0;
        int best = 0;
        for (int i = 0; i < a.Length; i++) {
            sum += a[i];
            if (firstIndex.TryGetValue(sum, out int first)) {
                best = Math.Max(best, i - first);
            } else {
                firstIndex[sum] = i;
            }
        }
        return best;
    }
}
```

Time: `O(n)` average; space: `O(n)`.
