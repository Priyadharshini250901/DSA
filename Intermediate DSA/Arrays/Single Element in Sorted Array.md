# Single Element in a Sorted Array

## Problem

In a sorted array where every value appears exactly twice except one value that appears once, return the single value.

## Approach

Binary-search pair boundaries. Before the unique element, pairs start at even indices; after it, they start at odd indices.

## C# solution

```csharp
using System;

class SingleElementSortedArray {
    public int find(int[] values) {
        if (values == null || values.Length == 0 || (values.Length & 1) == 0)
            throw new ArgumentException("Expected a non-empty odd-length array.");
        int left = 0, right = values.Length - 1;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if ((middle & 1) == 1) middle--;
            if (values[middle] == values[middle + 1]) left = middle + 2;
            else right = middle;
        }
        return values[left];
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
