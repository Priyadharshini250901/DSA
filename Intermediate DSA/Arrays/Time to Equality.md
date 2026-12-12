# Time to Equality

## Problem

In one operation, increment exactly `n - 1` array elements by one. Return the minimum number of operations needed to make every element equal.

This standard contract is assumed because the source names the problem without giving its statement.

## Approach

Incrementing all but one element is equivalent to decrementing the remaining element. The minimum operations therefore equal the sum of each value's difference from the maximum.

## C# solution

```csharp
using System;

class TimeToEquality {
    public long minimumOperations(int[] values) {
        if (values.Length == 0) return 0;
        int maximum = values[0];
        long sum = 0;
        foreach (int value in values) {
            maximum = Math.Max(maximum, value);
            sum += value;
        }
        return (long) maximum * values.Length - sum;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
