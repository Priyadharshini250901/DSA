# Unique Paths in a Grid

**Problem.** Count paths from the top-left to bottom-right of an unobstructed `m × n` grid using only right and down moves.

**Approach.** Each cell's path count is the sum of the counts from above and from the left.

```csharp
using System;
using System.Numerics;

public class Solution
{
    public BigInteger UniquePaths(int m, int n)
    {
        if (m <= 0 || n <= 0) return BigInteger.Zero;
        var dp = new BigInteger[n]; dp[0] = BigInteger.One;
        for (int r = 0; r < m; r++)
            for (int c = 1; c < n; c++) dp[c] += dp[c - 1];
        return dp[n - 1];
    }
}
```

**Complexity:** `O(mn)` time and `O(n)` space.
