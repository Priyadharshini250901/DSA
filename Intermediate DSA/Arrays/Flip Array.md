# Flip Array

## Problem

Given non-negative values, flip the signs of some elements so that the absolute value of the resulting sum is as small as possible. Among equally good results, minimize the number of flipped elements.

The source gives only the title; this is the common minimum-flips contract.

## Approach

Flipping a subset with sum `s` changes the total to `total - 2s`. Therefore maximize `s <= total / 2`, while storing the fewest flips needed for each sum.

## C# solution

```csharp
using System;

class FlipArray {
    public int minimumFlips(int[] values) {
        long total = 0;
        foreach (int value in values) {
            if (value < 0) throw new ArgumentException("Values must be non-negative.");
            total += value;
        }
        int limit = checked((int)(total / 2));
        int unreachable = values.Length + 1;
        int[] flips = new int[limit + 1];
        Array.Fill(flips, unreachable);
        flips[0] = 0;
        foreach (int value in values) {
            if (value > limit) continue;
            for (int sum = limit; sum >= value; sum--) {
                if (flips[sum - value] != unreachable)
                    flips[sum] = Math.Min(flips[sum], flips[sum - value] + 1);
            }
        }
        for (int sum = limit; sum >= 0; sum--)
            if (flips[sum] != unreachable) return flips[sum];
        return 0;
    }
}
```

## Complexity

- Time: `O(n × total)`.
- Extra space: `O(total)`.
