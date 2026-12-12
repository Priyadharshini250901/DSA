# Maximum Subarray Sum

## Problem

Find the maximum sum of any non-empty contiguous subarray.

## Approach

Kadane's algorithm compares extending the current subarray with starting a new one at each element.

## C# solution

```csharp
using System;

class Solution {
    public long maxSubarraySum(int[] a) {
        if (a.Length == 0) throw new ArgumentException("array must not be empty");
        long current = a[0];
        long best = a[0];
        for (int i = 1; i < a.Length; i++) {
            current = Math.Max(a[i], current + a[i]);
            best = Math.Max(best, current);
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
