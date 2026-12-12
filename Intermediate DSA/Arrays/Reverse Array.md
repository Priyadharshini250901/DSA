# Reverse an Array

## Problem

Reverse all elements in an integer array in place.

## Approach

Swap symmetric elements while moving two pointers toward the center.

## C# solution

```csharp
class Solution {
    public void reverse(int[] values) {
        int left = 0;
        int right = values.Length - 1;
        while (left < right) {
            int temp = values[left];
            values[left++] = values[right];
            values[right--] = temp;
        }
    }
}
```

Time: `O(n)`; space: `O(1)`.
