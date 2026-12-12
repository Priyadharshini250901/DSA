# Cutting a Rod

**Problem.** Given prices where `prices[i-1]` is the value of a rod piece of length `i`, maximize the total value obtainable by cutting a rod of length `n`. The source gives no cut cost.

**Approach.** For each rod length, try every possible first piece and combine its price with the best remainder.

```csharp
using System;

public class Solution
{
    public long MaxRodValue(int[] prices, int n)
    {
        if (prices == null || n < 0) throw new ArgumentException();
        var dp = new long[n + 1];
        for (int length = 1; length <= n; length++)
            for (int piece = 1; piece <= length && piece <= prices.Length; piece++)
                dp[length] = Math.Max(dp[length], prices[piece - 1] + dp[length - piece]);
        return dp[n];
    }
}
```

**Complexity:** `O(n²)` time and `O(n)` space.
