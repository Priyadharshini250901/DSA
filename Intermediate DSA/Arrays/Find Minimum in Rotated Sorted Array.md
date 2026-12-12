# Find the Minimum in a Rotated Sorted Array

## Problem

Return the minimum value from a non-empty ascending array rotated an unknown number of positions. Duplicates are allowed.

## Approach

Compare the middle value with the rightmost value. When they are equal, discard one right endpoint; otherwise retain the half containing the minimum.

## C# solution

```csharp
using System;

class MinimumInRotatedArray {
    public int findMin(int[] values) {
        if (values.Length == 0) throw new ArgumentException("Array must not be empty.");
        int left = 0, right = values.Length - 1;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (values[middle] < values[right]) right = middle;
            else if (values[middle] > values[right]) left = middle + 1;
            else right--;
        }
        return values[left];
    }
}
```

## Complexity

- Average time: `O(log n)`; worst case with duplicates: `O(n)`.
- Extra space: `O(1)`.
