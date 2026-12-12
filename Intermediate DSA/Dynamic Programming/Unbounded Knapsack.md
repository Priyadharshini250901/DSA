# Unbounded Knapsack

**Problem.** Given positive item weights and values and a capacity, maximize value when each item may be selected any number of times.

**Approach.** Process capacities upward for each item so the current item can be reused.

```csharp
using System;

public class Solution
{
    public long UnboundedKnapsack(int[] weights, int[] values, int capacity)
    {
        if (weights == null || values == null || weights.Length != values.Length)
            throw new ArgumentException("Item arrays must have equal lengths.");
        var dp = new long[capacity + 1];
        for (int i = 0; i < weights.Length; i++)
        {
            if (weights[i] <= 0) throw new ArgumentException("Weights must be positive.");
            for (int c = weights[i]; c <= capacity; c++)
                dp[c] = Math.Max(dp[c], dp[c - weights[i]] + values[i]);
        }
        return dp[capacity];
    }
}
```

**Complexity:** `O(nW)` time and `O(W)` space.
