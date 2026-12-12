# Maximum Stock Profit with at Most Two Transactions

## Problem

Given daily prices, maximize profit using at most two non-overlapping buy/sell transactions.

## Approach

Track the best balance after the first buy, first sale, second buy, and second sale while scanning once.

## C# solution

```csharp
using System;

class Solution {
    public int maxProfitTwoTransactions(int[] prices) {
        int buy1 = int.MinValue;
        int sell1 = 0;
        int buy2 = int.MinValue;
        int sell2 = 0;
        foreach (int price  in prices) {
            buy1 = Math.Max(buy1, -price);
            sell1 = Math.Max(sell1, buy1 + price);
            buy2 = Math.Max(buy2, sell1 - price);
            sell2 = Math.Max(sell2, buy2 + price);
        }
        return sell2;
    }
}
```

Time: `O(n)`; space: `O(1)`.
