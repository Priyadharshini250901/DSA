# Pick from Both Sides

## Problem

Choose exactly `b` elements from the beginning and/or end of an array to maximize the sum.

## Approach

Start with all `b` elements taken from the left. Replace one left element at a time with an element from the right and retain the best sum.

## C# solution

```csharp
using System;

class Solution {
    public long maxSum(int[] a, int b) {
        if (b < 0 || b > a.Length) {
            throw new ArgumentException("b must be between 0 and array length");
        }
        long sum = 0;
        for (int i = 0; i < b; i++) sum += a[i];
        long best = sum;
        for (int takenFromRight = 1; takenFromRight <= b; takenFromRight++) {
            sum += a[a.Length - takenFromRight] - a[b - takenFromRight];
            best = Math.Max(best, sum);
        }
        return best;
    }
}
```

Time: `O(b)`; space: `O(1)`.
