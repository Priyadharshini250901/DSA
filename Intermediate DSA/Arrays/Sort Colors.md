# Sort Colors

## Problem

Sort an array containing only `0`, `1`, and `2` in place.

## Approach

Use the Dutch National Flag algorithm with low, current, and high pointers.

## C# solution

```csharp
using System;

class Solution {
    public void sortColors(int[] a) {
        int low = 0;
        int current = 0;
        int high = a.Length - 1;
        while (current <= high) {
            if (a[current] == 0) {
                swap(a, low++, current++);
            } else if (a[current] == 1) {
                current++;
            } else if (a[current] == 2) {
                swap(a, current, high--);
            } else {
                throw new ArgumentException("values must be 0, 1, or 2");
            }
        }
    }

    private void swap(int[] a, int i, int j) {
        int temp = a[i];
        a[i] = a[j];
        a[j] = temp;
    }
}
```

Time: `O(n)`; space: `O(1)`.
