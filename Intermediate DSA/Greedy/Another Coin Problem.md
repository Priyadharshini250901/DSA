# Another Coin Problem

**Problem.** Find the minimum number of coins needed to make amount `n`, where denominations are powers of five: `1, 5, 25, 125, ...`. The source gives only the title; this common contract is assumed.

**Approach.** Greedily take as many as possible of each denomination, largest first.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int MinimumCoins(long amount)
    {
        if (amount < 0) throw new ArgumentOutOfRangeException(nameof(amount));
        var coins = new List<long>();
        for (long coin = 1; coin <= amount; )
        {
            coins.Add(coin);
            if (coin > amount / 5) break;
            coin *= 5;
        }
        int count = 0;
        for (int i = coins.Count - 1; i >= 0; i--)
        {
            count += (int)(amount / coins[i]);
            amount %= coins[i];
        }
        return count;
    }
}
```

**Complexity:** `O(log_5 n)` time and space.
