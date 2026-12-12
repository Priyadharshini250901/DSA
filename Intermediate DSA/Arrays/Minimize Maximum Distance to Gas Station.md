# Minimize the Maximum Distance to Gas Station

## Problem

Given sorted existing station positions and `k` additional stations, place the new stations to minimize the largest distance between adjacent stations.

The source gives only the title; this solution assumes the standard one-dimensional placement problem and returns a floating-point distance.

## Approach

Binary-search the largest allowed gap. A gap of length `d` requires `ceil(gap / d) - 1` added stations.

## C# solution

```csharp
using System;

class GasStationSpacing {
    public double minimumMaximumGap(int[] positions, int k) {
        if (k < 0) throw new ArgumentOutOfRangeException(nameof(k));
        if (positions.Length < 2) return 0.0;
        double low = 0.0, high = 0.0;
        for (int i = 1; i < positions.Length; i++) {
            if (positions[i] < positions[i - 1])
                throw new ArgumentException("Positions must be sorted.");
            high = Math.Max(high, (long)positions[i] - positions[i - 1]);
        }
        if (high == 0.0) return 0.0;
        for (int iteration = 0; iteration < 80; iteration++) {
            double allowedGap = (low + high) / 2.0;
            long needed = 0;
            for (int i = 1; i < positions.Length; i++) {
                double gap = (long)positions[i] - positions[i - 1];
                double additions = Math.Ceiling(gap / allowedGap) - 1.0;
                if (additions > k - needed) {
                    needed = (long)k + 1;
                    break;
                }
                needed += (long)additions;
            }
            if (needed > k) low = allowedGap;
            else high = allowedGap;
        }
        return high;
    }
}
```

## Complexity

- Time: `O(80n)`, with a fixed number of binary-search iterations.
- Extra space: `O(1)`.
