# Maximum Stock Profit with at Most Two Transactions

## Problem

Given daily prices, maximize profit using at most two non-overlapping buy/sell transactions.

## Approach

Track the best balance after the first buy, first sale, second buy, and second sale while scanning once.

## Java solution

```java
class Solution {
    public int maxProfitTwoTransactions(int[] prices) {
        int buy1 = Integer.MIN_VALUE;
        int sell1 = 0;
        int buy2 = Integer.MIN_VALUE;
        int sell2 = 0;
        for (int price : prices) {
            buy1 = Math.max(buy1, -price);
            sell1 = Math.max(sell1, buy1 + price);
            buy2 = Math.max(buy2, sell1 - price);
            sell2 = Math.max(sell2, buy2 + price);
        }
        return sell2;
    }
}
```

Time: `O(n)`; space: `O(1)`.
