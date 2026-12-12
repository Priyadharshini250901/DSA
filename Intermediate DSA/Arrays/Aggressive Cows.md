# Aggressive Cows

## Problem

Given stall positions and a number of cows, place one cow per stall to maximize the minimum distance between any two placed cows.

The source names the problem but gives no contract details; this is the standard placement formulation.

## Approach

Sort the positions and binary-search the minimum distance. Greedily place each next cow in the earliest stall at least that far from the last.

## C# solution

```csharp
using System;

class AggressiveCows {
    public long maximumMinimumDistance(int[] stalls, int cows) {
        if (cows <= 0 || stalls.Length < cows) return -1;
        if (cows == 1) return 0;
        int[] positions = (int[])stalls.Clone();
        Array.Sort(positions);
        long left = 0, right = (long)positions[positions.Length - 1] - positions[0];
        while (left < right) {
            long distance = left + (right - left + 1) / 2;
            if (canPlace(positions, cows, distance)) left = distance;
            else right = distance - 1;
        }
        return left;
    }

    private bool canPlace(int[] positions, int cows, long distance) {
        int placed = 1;
        long last = positions[0];
        for (int i = 1; i < positions.Length && placed < cows; i++) {
            if ((long)positions[i] - last >= distance) {
                last = positions[i];
                placed++;
            }
        }
        return placed == cows;
    }
}
```

## Complexity

- Time: `O(n log R)`, where `R` is the stall-position range.
- Extra space: `O(n)` for a sorted copy.
