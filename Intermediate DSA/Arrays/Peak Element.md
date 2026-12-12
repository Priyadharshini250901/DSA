# Find a Peak Element

## Problem

Return an index whose value is greater than or equal to its existing neighbors. Treat values beyond either end as negative infinity.

## Approach

If the middle value is smaller than the next one, a peak exists to the right; otherwise a peak exists at or to the left. Binary search narrows the interval.

## C# solution

```csharp
using System;

class PeakElement {
    public int findPeak(int[] values) {
        if (values.Length == 0) return -1;
        int left = 0, right = values.Length - 1;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (values[middle] < values[middle + 1]) left = middle + 1;
            else right = middle;
        }
        return left;
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
