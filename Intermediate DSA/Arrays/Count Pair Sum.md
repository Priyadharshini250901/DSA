# Count Pairs with a Given Sum

## Problem

Count index pairs `(i, j)` with `i < j` whose values sum to `target`. Each pair of indices is counted once.

This contract is assumed from the source title.

## Approach

For each value, add the number of earlier values equal to its complement, then record the current value's frequency.

## C# solution

```csharp
using System.Collections.Generic;

class CountPairSum {
    public long count(int[] values, long target) {
        Dictionary<long, long> frequency = new Dictionary<long, long>();
        long pairs = 0;
        foreach (int value in values) {
            long complement = target - value;
            if (frequency.TryGetValue(complement, out long count)) pairs += count;
            frequency[value] = frequency.TryGetValue(value, out count) ? count + 1 : 1;
        }
        return pairs;
    }
}
```

## Complexity

- Time: `O(n)` average.
- Extra space: `O(u)` for `u` distinct values.
