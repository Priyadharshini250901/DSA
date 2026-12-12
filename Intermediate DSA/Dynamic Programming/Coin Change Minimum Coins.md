# Coin Change

**Problem.** Return the minimum number of coins needed to make `amount` using unlimited coins, or `-1` if it is impossible.

**Approach.** For each amount, use one plus the best solution after removing each possible coin.

```csharp
using System;

public class Solution
{
    public int CoinChange(int[] coins, int amount)
    {
        if (coins == null || amount < 0) throw new ArgumentException();
        var dp = new int[amount + 1]; Array.Fill(dp, amount + 1); dp[0] = 0;
        foreach (int coin in coins)
        {
            if (coin <= 0) throw new ArgumentException("Coin values must be positive.");
            for (int sum = coin; sum <= amount; sum++)
                dp[sum] = Math.Min(dp[sum], dp[sum - coin] + 1);
        }
        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```

**Complexity:** `O(nA)` time and `O(A)` space.
