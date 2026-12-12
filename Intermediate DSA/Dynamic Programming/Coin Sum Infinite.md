# Coin Sum Infinite / Coin Change II

**Problem.** Count combinations of coin denominations that sum to `amount` when each denomination may be used unlimited times. Different coin orderings are not considered different combinations. The source's “Coin Change II” is the same contract and is covered here.

**Approach.** Iterate coins outside the amount loop so each combination is counted once.

```csharp
using System;
using System.Numerics;

public class Solution
{
    public BigInteger CoinSumInfinite(int[] coins, int amount)
    {
        if (coins == null || amount < 0) throw new ArgumentException();
        var dp = new BigInteger[amount + 1]; dp[0] = BigInteger.One;
        foreach (int coin in coins)
        {
            if (coin <= 0) throw new ArgumentException("Coin values must be positive.");
            for (int sum = coin; sum <= amount; sum++) dp[sum] += dp[sum - coin];
        }
        return dp[amount];
    }
}
```

**Complexity:** `O(nA)` time and `O(A)` space.
