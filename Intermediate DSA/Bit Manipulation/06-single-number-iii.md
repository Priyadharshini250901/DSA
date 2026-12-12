# Single Number III

## Problem
In an array where every value appears exactly twice except for two distinct values, find those two unique values.

## Approach
XOR of the whole array is `a ^ b`, which is nonzero. Its lowest set bit marks a position where `a` and `b` differ. Partition values by that bit and XOR each group separately.

## Java Solution
```java
class SingleNumberIII {
    // The returned order is not specified.
    static int[] findTwo(int[] values) {
        if (values == null) throw new IllegalArgumentException("Input must not be null");
        int combinedXor = 0;
        for (int value : values) combinedXor ^= value;
        if (combinedXor == 0)
            throw new IllegalArgumentException("Expected two distinct unpaired values");

        int distinguishingBit = combinedXor & -combinedXor;
        int first = 0, second = 0;
        for (int value : values) {
            if ((value & distinguishingBit) == 0) first ^= value;
            else second ^= value;
        }
        return new int[] { first, second };
    }
}
```

Example: `[1, 2, 1, 3, 2, 5]` returns the two values `3` and `5`.

## Complexity
- Time: `O(n)`
- Extra space: `O(1)` apart from the two-value result.
