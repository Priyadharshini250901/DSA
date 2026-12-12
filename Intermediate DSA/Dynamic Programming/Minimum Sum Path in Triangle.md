# Minimum Sum Path in Triangle

**Problem.** Return the minimum sum along a path from the triangle's top to bottom, moving each row to the same index or the next index.

**Approach.** Work upward from the last row, replacing each value with itself plus the cheaper of its two children.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long MinimumTotal(IList<IList<int>> triangle)
    {
        if (triangle == null || triangle.Count == 0) return 0;
        var dp = new long[triangle[triangle.Count - 1].Count];
        for (int j = 0; j < dp.Length; j++) dp[j] = triangle[triangle.Count - 1][j];
        for (int r = triangle.Count - 2; r >= 0; r--)
            for (int c = 0; c <= r; c++)
                dp[c] = triangle[r][c] + Math.Min(dp[c], dp[c + 1]);
        return dp[0];
    }
}
```

**Complexity:** `O(n²)` time and `O(n)` space for `n` rows.
