# Best Time to Buy and Sell Stock

## Problem

Return the maximum profit from one buy followed by one sell. If no positive profit is possible, return zero.

## C# solution

```csharp
using System;

class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = int.MaxValue;
        int best = 0;
        foreach (int price  in prices) {
            minPrice = Math.Min(minPrice, price);
            best = Math.Max(best, price - minPrice);
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.

## Unlimited transactions

When multiple transactions are allowed but positions cannot overlap, sum every positive day-to-day increase:

```csharp
using System;

class Solution {
    public long maxProfitUnlimited(int[] prices) {
        long profit = 0;
        for (int i = 1; i < prices.Length; i++) {
            profit += Math.Max(0, prices[i] - prices[i - 1]);
        }
        return profit;
    }
}
```

Time: `O(n)`; space: `O(1)`.
