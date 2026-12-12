# Reverse a Subarray

## Problem

Reverse the elements between inclusive indices `left` and `right` in place.

## Approach

Swap the two ends of the requested range and move inward.

## C# solution

```csharp
using System;

class ReverseSubarray {
    public void reverse(int[] values, int left, int right) {
        if (left < 0 || right >= values.Length || left > right)
            throw new ArgumentOutOfRangeException();
        while (left < right) {
            int temporary = values[left];
            values[left++] = values[right];
            values[right--] = temporary;
        }
    }
}
```

## Complexity

- Time: `O(right - left + 1)`.
- Extra space: `O(1)`.
