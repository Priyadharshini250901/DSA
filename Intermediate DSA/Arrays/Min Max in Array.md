# Minimum and Maximum in an Array

## Problem

Return both the smallest and largest values in a non-empty array.

## C# solution

```csharp
using System;

class Solution {
    public int[] minMax(int[] a) {
        if (a.Length == 0) throw new ArgumentException("array must not be empty");
        int min = a[0];
        int max = a[0];
        foreach (int value  in a) {
            min = Math.Min(min, value);
            max = Math.Max(max, value);
        }
        return new int[] {min, max};
    }
}
```

Time: `O(n)`; space: `O(1)`.
