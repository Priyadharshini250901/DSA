# Kth Smallest Element

## Problem

Return the `k`th smallest element, counting duplicates.

## Approach

Sort a copy to preserve the input array, then read the element at index `k-1`.

## C# solution

```csharp
using System;

class Solution {
    public int kthSmallest(int[] values, int k) {
        if (k < 1 || k > values.Length) {
            throw new ArgumentException("k must be between 1 and array length");
        }
        int[] sorted = (int[])values.Clone();
        Array.Sort(sorted);
        return sorted[k - 1];
    }
}
```

Time: `O(n log n)`; space: `O(n)`.
