# Tushar's Birthday Party

**Problem.** Given capacities to satisfy, dish sizes, and dish costs, find the minimum cost to satisfy each capacity using unlimited dishes, then sum the costs for all people. The source title is mapped to this standard problem contract.

**Approach.** For every requested capacity, compute an unbounded minimum-cost DP using the dish sizes and costs.

```csharp
using System;

public class Solution
{
    public long MinimumPartyCost(int[] capacities, int[] sizes, int[] costs)
    {
        if (capacities == null || sizes == null || costs == null || sizes.Length != costs.Length)
            throw new ArgumentException("Invalid input arrays.");
        int max = capacities.Length == 0 ? 0 : Max(capacities);
        const long Inf = long.MaxValue / 4;
        var dp = new long[max + 1]; Array.Fill(dp, Inf); dp[0] = 0;
        for (int c = 1; c <= max; c++)
            for (int i = 0; i < sizes.Length; i++)
                if (sizes[i] > 0 && sizes[i] <= c && dp[c - sizes[i]] != Inf)
                    dp[c] = Math.Min(dp[c], dp[c - sizes[i]] + costs[i]);
        long total = 0;
        foreach (int capacity in capacities)
        {
            if (capacity < 0 || dp[capacity] == Inf) throw new ArgumentException("A capacity cannot be filled.");
            total += dp[capacity];
        }
        return total;
    }
    private int Max(int[] a) { int m = 0; foreach (int x in a) m = Math.Max(m, x); return m; }
}
```

**Complexity:** `O(maxCapacity · numberOfDishes + numberOfPeople)` time and `O(maxCapacity)` space.
