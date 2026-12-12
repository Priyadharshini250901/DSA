# Smallest Subarray Containing the Array Minimum and Maximum

## Problem

Return the length of the shortest contiguous subarray that contains at least one occurrence of both the global minimum and global maximum.

## C# solution

```csharp
using System;

class Solution {
    public int smallestLength(int[] a) {
        if (a.Length == 0) return 0;
        int min = a[0], max = a[0];
        foreach (int value  in a) {
            min = Math.Min(min, value);
            max = Math.Max(max, value);
        }
        if (min == max) return 1;

        int lastMin = -1, lastMax = -1, best = a.Length;
        for (int i = 0; i < a.Length; i++) {
            if (a[i] == min) {
                lastMin = i;
                if (lastMax >= 0) best = Math.Min(best, i - lastMax + 1);
            }
            if (a[i] == max) {
                lastMax = i;
                if (lastMin >= 0) best = Math.Min(best, i - lastMin + 1);
            }
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
