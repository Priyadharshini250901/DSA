# Kth Element of Two Sorted Arrays

## Problem

Return the `k`th smallest element in the combined sorted order of two sorted arrays, using one-based `k`.

## Approach

Binary-search a partition in the shorter array, using the same partition invariant as the median-of-two-sorted-arrays problem.

## C# solution

```csharp
using System;

class Solution {
    public int kthElement(int[] a, int[] b, int k) {
        if (a.Length > b.Length) return kthElement(b, a, k);
        if (k < 1 || k > a.Length + b.Length) {
            throw new ArgumentException("k is output of range");
        }
        int low = Math.Max(0, k - b.Length);
        int high = Math.Min(k, a.Length);
        while (low <= high) {
            int cutA = low + (high - low) / 2;
            int cutB = k - cutA;
            int leftA = cutA == 0 ? int.MinValue : a[cutA - 1];
            int rightA = cutA == a.Length ? int.MaxValue : a[cutA];
            int leftB = cutB == 0 ? int.MinValue : b[cutB - 1];
            int rightB = cutB == b.Length ? int.MaxValue : b[cutB];
            if (leftA <= rightB && leftB <= rightA) return Math.Max(leftA, leftB);
            if (leftA > rightB) high = cutA - 1;
            else low = cutA + 1;
        }
        throw new ArgumentException("inputs must be sorted");
    }
}
```

Time: `O(log(min(n,m)))`; space: `O(1)`.
