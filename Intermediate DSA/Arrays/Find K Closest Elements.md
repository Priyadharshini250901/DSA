# Find K Closest Elements

## Problem

Given a sorted array, return the `k` values closest to `x`, ordered ascending. When distances tie, prefer the smaller value.

## Approach

Binary-search the left edge of a window of length `k`. Compare the excluded values on either side to decide which side of the window to move.

## C# solution

```csharp
using System;

class KClosestElements {
    public int[] find(int[] values, int k, int x) {
        if (k < 0 || k > values.Length) throw new ArgumentOutOfRangeException(nameof(k));
        int left = 0, right = values.Length - k;
        while (left < right) {
            int middle = left + (right - left) / 2;
            long leftDistance = (long)x - values[middle];
            long rightDistance = (long)values[middle + k] - x;
            if (leftDistance > rightDistance) left = middle + 1;
            else right = middle;
        }
        int[] result = new int[k];
        Array.Copy(values, left, result, 0, k);
        return result;
    }
}
```

## Complexity

- Time: `O(log(n - k) + k)`.
- Extra space: `O(k)` for the result.
