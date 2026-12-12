# Arranging Coins

This is also known as the source's “Maximum Height of Staircase” problem.

## Problem

Given `n` coins, return the number of complete staircase rows that can be formed, where row `r` uses `r` coins.

## Approach

Binary-search the greatest row count whose triangular number does not exceed `n`.

## C# solution

```csharp
using System;

class ArrangingCoins {
    public long completeRows(long coins) {
        if (coins < 0) throw new ArgumentOutOfRangeException(nameof(coins));
        long left = 0, right = Math.Min(coins, 4_294_967_295L);
        while (left < right) {
            long middle = left + (right - left + 1) / 2;
            long first = (middle & 1L) == 0 ? middle / 2 : middle;
            long second = (middle & 1L) == 0 ? middle + 1 : (middle + 1) / 2;
            if (first * second <= coins) left = middle;
            else right = middle - 1;
        }
        return left;
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
