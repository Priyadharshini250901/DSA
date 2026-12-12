# Random Pick with Weight

## Problem

Given non-negative weights with positive total weight, return an index at random with probability proportional to its weight.

## Approach

Build cumulative weights. A uniform random value in `[0, total)` maps to the first prefix sum greater than that value.

## C# solution

```csharp
using System;

class WeightedPicker {
    private readonly long[] prefix;
    private readonly long total;

    public WeightedPicker(int[] weights) {
        prefix = new long[weights.Length];
        long running = 0;
        for (int i = 0; i < weights.Length; i++) {
            if (weights[i] < 0) throw new ArgumentException("Weights must be non-negative.");
            running += weights[i];
            prefix[i] = running;
        }
        if (running <= 0) throw new ArgumentException("Total weight must be positive.");
        total = running;
    }

    public int pickIndex() {
        long choice = Random.Shared.NextInt64(total);
        int left = 0, right = prefix.Length;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (prefix[middle] <= choice) left = middle + 1;
            else right = middle;
        }
        return left;
    }
}
```

## Complexity

- Preprocessing: `O(n)` time and space.
- Each pick: `O(log n)` time.
