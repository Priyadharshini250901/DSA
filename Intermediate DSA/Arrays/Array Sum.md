# Sum of an Array

## Problem

Return the sum of all values in an integer array.

## Approach

Accumulate the values in a `long` to reduce overflow risk.

## C# solution

```csharp
class ArraySum {
    public long sum(int[] values) {
        long total = 0;
        foreach (int value in values) total += value;
        return total;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
