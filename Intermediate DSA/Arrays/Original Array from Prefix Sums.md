# Recover an Array from Prefix Sums

## Problem

Given inclusive prefix sums `prefix[i] = values[0] + ... + values[i]`, recover the original integer array.

## Approach

The first value equals the first prefix sum. Every later value is the difference between adjacent prefix sums.

## C# solution

```csharp
class RecoverFromPrefixSums {
    public long[] recover(long[] prefix) {
        long[] values = new long[prefix.Length];
        if (prefix.Length == 0) return values;
        values[0] = prefix[0];
        for (int i = 1; i < prefix.Length; i++)
            values[i] = prefix[i] - prefix[i - 1];
        return values;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(n)` for the returned array.
