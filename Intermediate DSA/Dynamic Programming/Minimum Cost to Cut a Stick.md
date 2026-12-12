# Minimum Cost to Cut a Stick

**Problem.** Given stick length `n` and required cut positions, return the minimum total cost when each cut costs the current stick segment's length.

**Approach.** Sort cut positions, add the two ends, and use interval DP over each possible first cut.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int MinCost(int n, int[] cuts)
    {
        if (cuts == null) throw new ArgumentNullException(nameof(cuts));
        var points = new List<int> { 0 }; points.AddRange(cuts); points.Add(n); points.Sort();
        int m = points.Count;
        var dp = new int[m, m];
        for (int len = 2; len < m; len++)
            for (int left = 0; left + len < m; left++)
            {
                int right = left + len; dp[left, right] = int.MaxValue;
                for (int cut = left + 1; cut < right; cut++)
                    dp[left, right] = Math.Min(dp[left, right],
                        points[right] - points[left] + dp[left, cut] + dp[cut, right]);
            }
        return dp[0, m - 1];
    }
}
```

**Complexity:** `O(c³)` time and `O(c²)` space for `c` cut positions.
