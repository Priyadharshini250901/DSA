# Koko Eating Bananas

## Problem

Given non-negative pile sizes and `hours`, find the minimum positive integer eating speed that lets all bananas be eaten within the available hours. Each pile is eaten one at a time; a partially eaten pile still uses a full hour.

## Approach

Binary-search the speed. For a candidate speed, sum the ceiling of each pile divided by that speed.

## C# solution

```csharp
using System;

class KokoEatingBananas {
    public int minimumSpeed(int[] piles, int hours) {
        if (hours <= 0) throw new ArgumentOutOfRangeException(nameof(hours));
        long total = 0;
        int high = 0;
        foreach (int pile in piles) {
            if (pile < 0) throw new ArgumentException("Pile sizes must be non-negative.");
            total += pile;
            high = Math.Max(high, pile);
        }
        if (total == 0) return 0;
        if (hours < piles.Length) return -1;
        int left = 1, right = high;
        while (left < right) {
            int speed = left + (right - left) / 2;
            long needed = 0;
            foreach (int pile in piles) needed += ((long)pile + speed - 1) / speed;
            if (needed <= hours) right = speed;
            else left = speed + 1;
        }
        return left;
    }
}
```

## Complexity

- Time: `O(n log m)`, where `m` is the largest pile.
- Extra space: `O(1)`.
