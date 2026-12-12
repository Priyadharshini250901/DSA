# Single Number

## Problem
In an integer array where every value appears exactly twice except one value, find the value that appears once.

## Approach
XOR is commutative, `x ^ x == 0`, and `x ^ 0 == x`. XOR all values; paired values cancel, including negative values.

## C# solution
```csharp
using System;

class SingleNumber {
    static int find(int[] values) {
        if (values == null) throw new ArgumentException("Input must not be null");
        int unique = 0;
        foreach (int value  in values) unique ^= value;
        return unique;
    }
}
```

Example: `[4, 1, 2, 1, 2]` returns `4`. The input must satisfy the stated frequency condition.

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`.
