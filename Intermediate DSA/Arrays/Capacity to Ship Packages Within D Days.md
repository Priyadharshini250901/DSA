# Capacity to Ship Packages Within D Days

## Problem

Ship packages in their given order within at most `days` days. Return the smallest ship capacity that makes this possible.

## Approach

Binary-search capacity between the heaviest package and the total weight. Greedily start a new day when the next package would exceed the capacity.

## C# solution

```csharp
using System;

class ShipPackages {
    public long minimumCapacity(int[] weights, int days) {
        if (days <= 0) throw new ArgumentOutOfRangeException(nameof(days));
        long low = 0, high = 0;
        foreach (int weight in weights) {
            if (weight < 0) throw new ArgumentException("Weights must be non-negative.");
            low = Math.Max(low, weight);
            high += weight;
        }
        while (low < high) {
            long capacity = low + (high - low) / 2;
            int requiredDays = 1;
            long load = 0;
            foreach (int weight in weights) {
                if (load + weight > capacity) {
                    requiredDays++;
                    load = 0;
                }
                load += weight;
            }
            if (requiredDays <= days) high = capacity;
            else low = capacity + 1;
        }
        return low;
    }
}
```

## Complexity

- Time: `O(n log(sum(weights)))`.
- Extra space: `O(1)`.
