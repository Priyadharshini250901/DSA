# Minimum Number of Squares

**Problem.** Return the fewest perfect-square numbers that sum to a non-negative integer `n`.

**Approach.** For each total, try every square not exceeding it and retain the best subproblem result.

```csharp
using System;

public class Solution
{
    public int MinSquares(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        var dp = new int[n + 1];
        for (int x = 1; x <= n; x++)
        {
            dp[x] = x;
            for (int s = 1; s * s <= x; s++) dp[x] = Math.Min(dp[x], 1 + dp[x - s * s]);
        }
        return dp[n];
    }
}
```

**Complexity:** `O(n√n)` time and `O(n)` space.
