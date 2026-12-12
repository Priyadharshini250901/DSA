# Maximum Product of Two Numbers

## Problem

Return the largest product formed by any two distinct array elements.

## Approach

The answer is either the product of the two largest values or the two smallest values (which may both be negative).

## C# solution

```csharp
using System;

class Solution {
    public long maximumProductPair(int[] a) {
        if (a.Length < 2) throw new ArgumentException("at least two values are required");
        long largest = long.MinValue, secondLargest = long.MinValue;
        long smallest = long.MaxValue, secondSmallest = long.MaxValue;
        foreach (int value  in a) {
            if (value > largest) {
                secondLargest = largest;
                largest = value;
            } else if (value > secondLargest) {
                secondLargest = value;
            }
            if (value < smallest) {
                secondSmallest = smallest;
                smallest = value;
            } else if (value < secondSmallest) {
                secondSmallest = value;
            }
        }
        return Math.Max(largest * secondLargest, smallest * secondSmallest);
    }
}
```

Time: `O(n)`; space: `O(1)`.
