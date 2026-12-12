# Maximum Stock Profit with at Most K Transactions

## Problem

Maximize stock-trading profit with at most `k` buy/sell transactions. You must sell before buying again.

## Approach

Dynamic programming tracks the best profit for each transaction count and day. When `k >= n/2`, the transaction limit cannot restrict profit, so sum all positive price increases.

## C# solution

```csharp
using System;

class Solution {
    public long maxProfit(int[] prices, int k) {
        if (k <= 0 || prices.Length < 2) return 0;
        int n = prices.Length;
        if (k >= n / 2) {
            long profit = 0;
            for (int i = 1; i < n; i++) {
                profit += Math.Max(0, prices[i] - prices[i - 1]);
            }
            return profit;
        }

        long[][] dp = new long[k + 1][];
        for (int t = 0; t <= k; t++) dp[t] = new long[n];
        for (int t = 1; t <= k; t++) {
            long bestBuy = -prices[0];
            for (int day = 1; day < n; day++) {
                dp[t][day] = Math.Max(dp[t][day - 1], prices[day] + bestBuy);
                bestBuy = Math.Max(bestBuy, dp[t - 1][day] - prices[day]);
            }
        }
        return dp[k][n - 1];
    }
}
```

Time: `O(k*n)`; space: `O(k*n)`.
