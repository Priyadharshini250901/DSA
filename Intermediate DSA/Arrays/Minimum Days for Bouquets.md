# Minimum Days to Make M Bouquets

## Problem

Each bouquet needs `flowersPerBouquet` adjacent flowers. Return the minimum day on which at least `bouquets` bouquets can be made, or `-1` if impossible.

## Approach

Binary-search the day. A linear scan counts consecutive flowers that have bloomed by that day.

## C# solution

```csharp
using System;

class Solution {
    public int minDays(int[] bloomDay, int bouquets, int flowersPerBouquet) {
        if (bouquets <= 0 || flowersPerBouquet <= 0) {
            throw new ArgumentException("counts must be positive");
        }
        if ((long) bouquets * flowersPerBouquet > bloomDay.Length) return -1;

        int low = int.MaxValue;
        int high = int.MinValue;
        foreach (int day  in bloomDay) {
            low = Math.Min(low, day);
            high = Math.Max(high, day);
        }
        while (low < high) {
            int day = low + (high - low) / 2;
            if (canMake(bloomDay, bouquets, flowersPerBouquet, day)) high = day;
            else low = day + 1;
        }
        return low;
    }

    private bool canMake(int[] days, int required, int size, int day) {
        int made = 0;
        int consecutive = 0;
        foreach (int bloom  in days) {
            if (bloom <= day) {
                if (++consecutive == size) {
                    made++;
                    consecutive = 0;
                    if (made == required) return true;
                }
            } else {
                consecutive = 0;
            }
        }
        return false;
    }
}
```

Time: `O(n log(maxDay-minDay))`; space: `O(1)`.
