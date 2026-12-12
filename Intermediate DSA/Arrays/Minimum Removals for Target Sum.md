# Minimum Removals from the Ends for a Target Sum

## Problem

Given an integer array and target `x`, remove elements from either end until their sum is exactly `x`. Return the minimum number removed, or `-1` if impossible.

The source only names the problem. This file assumes the common contract in which only a prefix and/or suffix may be removed.

## Approach

Removing a prefix and suffix with sum `x` is equivalent to keeping the longest subarray with sum `total - x`. Prefix sums find that subarray even when values are negative.

## C# solution

```csharp
using System.Collections.Generic;

class MinimumRemovalsTargetSum {
    public int minimumOperations(int[] values, long x) {
        long total = 0;
        foreach (int value in values) total += value;
        long wanted = total - x;
        Dictionary<long, int> firstIndex = new Dictionary<long, int>();
        firstIndex[0] = -1;
        long sum = 0;
        int longest = wanted == 0 ? 0 : -1;
        for (int i = 0; i < values.Length; i++) {
            sum += values[i];
            if (firstIndex.TryGetValue(sum - wanted, out int before))
                longest = System.Math.Max(longest, i - before);
            if (!firstIndex.ContainsKey(sum)) firstIndex[sum] = i;
        }
        return longest < 0 ? -1 : values.Length - longest;
    }
}
```

## Complexity

- Time: `O(n)` average.
- Extra space: `O(n)`.
