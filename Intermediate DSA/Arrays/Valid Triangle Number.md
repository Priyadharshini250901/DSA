# Valid Triangle Number

## Problem

Count index triplets that can form a non-degenerate triangle from three positive side lengths.

## Approach

Sort the values. For each largest side, use two pointers to count pairs whose sum is greater than it.

## C# solution

```csharp
using System;

class ValidTriangleNumber {
    public long count(int[] sides) {
        int[] values = (int[])sides.Clone();
        Array.Sort(values);
        long result = 0;
        for (int largest = values.Length - 1; largest >= 2; largest--) {
            int left = 0, right = largest - 1;
            while (left < right) {
                if ((long)values[left] + values[right] > values[largest]) {
                    result += right - left;
                    right--;
                } else {
                    left++;
                }
            }
        }
        return result;
    }
}
```

## Complexity

- Time: `O(n²)`.
- Extra space: `O(n)` for the sorted copy.
