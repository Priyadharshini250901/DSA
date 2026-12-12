# 0-1 Knapsack / 0-1 Knapsack II

**Problem.** Given item weights and values and a capacity, maximize the value of selected items without exceeding capacity; each item can be selected at most once. The source's “0-1 Knapsack II” title provides no distinct contract, so it is mapped to this standard variant.

**Approach.** Use a one-dimensional capacity DP, iterating capacities downward so an item cannot be reused.

```csharp
using System;

public class Solution
{
    public long Knapsack01(int[] weights, int[] values, int capacity)
    {
        if (weights == null || values == null || weights.Length != values.Length)
            throw new ArgumentException("Item arrays must have equal lengths.");
        var dp = new long[capacity + 1];
        for (int i = 0; i < weights.Length; i++)
            for (int c = capacity; c >= weights[i]; c--)
                dp[c] = Math.Max(dp[c], dp[c - weights[i]] + values[i]);
        return dp[capacity];
    }
}
```

**Complexity:** `O(nW)` time and `O(W)` space.
