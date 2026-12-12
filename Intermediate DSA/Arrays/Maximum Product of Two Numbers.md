# Maximum Product of Two Numbers

## Problem

Return the largest product formed by any two distinct array elements.

## Approach

The answer is either the product of the two largest values or the two smallest values (which may both be negative).

## Java solution

```java
class Solution {
    public long maximumProductPair(int[] a) {
        if (a.length < 2) throw new IllegalArgumentException("at least two values are required");
        long largest = Long.MIN_VALUE, secondLargest = Long.MIN_VALUE;
        long smallest = Long.MAX_VALUE, secondSmallest = Long.MAX_VALUE;
        for (int value : a) {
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
        return Math.max(largest * secondLargest, smallest * secondSmallest);
    }
}
```

Time: `O(n)`; space: `O(1)`.
