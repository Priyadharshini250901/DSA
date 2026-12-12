# Continuous Sum Query

## Problem

Apply multiple inclusive range additions to an initially zero array and return the resulting values.

## Approach

Use a difference array: add the increment at the range start and subtract it just after the range end. Prefix-sum the differences once.

## C# solution

```csharp
using System;

class Solution {
    public long[] applyRangeUpdates(int length, int[][] updates) {
        if (length < 0) throw new ArgumentException("length cannot be negative");
        long[] diff = new long[length + 1];
        foreach (int[] update  in updates) {
            int left = update[0];
            int right = update[1];
            int value = update[2];
            if (left < 0 || right < left || right >= length) {
                throw new ArgumentException("invalid inclusive range");
            }
            diff[left] += value;
            if (right + 1 < length) diff[right + 1] -= value;
        }
        long[] result = new long[length];
        long running = 0;
        for (int i = 0; i < length; i++) {
            running += diff[i];
            result[i] = running;
        }
        return result;
    }
}
```

Time: `O(n + q)`; space: `O(n)`.
