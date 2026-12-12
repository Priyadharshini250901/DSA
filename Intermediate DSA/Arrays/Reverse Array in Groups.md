# Reverse an Array in Groups

## Problem

Given an integer array and positive group size `k`, reverse each consecutive group in place. Reverse the final group even if it contains fewer than `k` elements.

The source gives only the title; reversing a partial final group is the assumed contract.

## Approach

Apply the two-pointer subarray reversal to each group boundary.

## C# solution

```csharp
using System;

class ReverseArrayInGroups {
    public void reverse(int[] values, int k) {
        if (k <= 0) throw new ArgumentOutOfRangeException(nameof(k));
        for (int start = 0; start < values.Length; start += k) {
            int left = start, right = start + Math.Min(k, values.Length - start) - 1;
            while (left < right) {
                int temporary = values[left];
                values[left++] = values[right];
                values[right--] = temporary;
            }
        }
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
