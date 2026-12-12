# Median of Two Sorted Arrays

## Problem

Return the median of two sorted arrays. The arrays may have different lengths and may be empty individually, but not both.

## Approach

Binary-search a partition in the shorter array. A valid partition has all values on the left no greater than values on the right.

## C# solution

```csharp
using System;

class Solution {
    public double findMedianSortedArrays(int[] a, int[] b) {
        if (a.Length > b.Length) return findMedianSortedArrays(b, a);
        if (a.Length + b.Length == 0) {
            throw new ArgumentException("at least one value is required");
        }

        int low = 0, high = a.Length;
        int half = (a.Length + b.Length + 1) / 2;
        while (low <= high) {
            int cutA = low + (high - low) / 2;
            int cutB = half - cutA;
            int leftA = cutA == 0 ? int.MinValue : a[cutA - 1];
            int rightA = cutA == a.Length ? int.MaxValue : a[cutA];
            int leftB = cutB == 0 ? int.MinValue : b[cutB - 1];
            int rightB = cutB == b.Length ? int.MaxValue : b[cutB];

            if (leftA <= rightB && leftB <= rightA) {
                if (((a.Length + b.Length) & 1) == 1) return Math.Max(leftA, leftB);
                return ((long) Math.Max(leftA, leftB) + Math.Min(rightA, rightB)) / 2.0;
            }
            if (leftA > rightB) high = cutA - 1;
            else low = cutA + 1;
        }
        throw new ArgumentException("inputs must be sorted");
    }
}
```

Time: `O(log(min(n,m)))`; space: `O(1)`.
