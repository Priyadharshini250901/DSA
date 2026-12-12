# Coin Sum Finite

**Problem.** Count subsets of a coin array that sum to `target`, using each array element at most once. The source gives only the title; this standard finite-supply interpretation is assumed.

**Approach.** Update subtotal counts in descending order for each coin so it cannot be reused.

```csharp
using System;
using System.Numerics;

public class Solution
{
    public BigInteger CoinSumFinite(int[] coins, int target)
    {
        if (coins == null || target < 0) throw new ArgumentException();
        var dp = new BigInteger[target + 1]; dp[0] = BigInteger.One;
        foreach (int coin in coins)
        {
            if (coin < 0) throw new ArgumentException("Coin values must be non-negative.");
            for (int sum = target; sum >= coin; sum--) dp[sum] += dp[sum - coin];
        }
        return dp[target];
    }
}
```

**Complexity:** `O(nT)` time and `O(T)` space.
