# Subarray with Given Sum

## Problem

For a non-negative integer array and target `k`, return the inclusive start and end indices of a contiguous subarray summing to `k`, or `[-1]` if none exists.

## Approach

Use a sliding window. This approach relies on non-negative values so shrinking the window cannot reduce the sum.

## C# solution

```csharp
using System;

class Solution {
    public int[] findSubarray(int[] a, long k) {
        int left = 0;
        long sum = 0;
        for (int right = 0; right < a.Length; right++) {
            if (a[right] < 0) {
                throw new ArgumentException("array must be non-negative");
            }
            sum += a[right];
            while (left <= right && sum > k) sum -= a[left++];
            if (sum == k && left <= right) return new int[] {left, right};
        }
        return new int[] {-1};
    }
}
```

Time: `O(n)`; space: `O(1)`.
