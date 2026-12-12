# Single Number II

## Problem

In an integer array where every value appears exactly three times except one value, find the value that appears once.

## Approach

Count set bits at every position. Each count modulo three is the corresponding bit of the unique value; unchecked conversion preserves negative `int` values.

## C# solution

```csharp
class SingleNumberII {
    public int find(int[] values) {
        uint result = 0;
        for (int bit = 0; bit < 32; bit++) {
            int count = 0;
            foreach (int value in values)
                if ((((uint)value >> bit) & 1U) != 0) count++;
            if (count % 3 != 0) result |= 1U << bit;
        }
        return unchecked((int)result);
    }
}
```

## Complexity

- Time: `O(32n)`, or `O(n)` for fixed-width integers.
- Extra space: `O(1)`.
