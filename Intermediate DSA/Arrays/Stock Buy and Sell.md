# Best Time to Buy and Sell Stock

## Problem

Return the maximum profit from one buy followed by one sell. If no positive profit is possible, return zero.

## Java solution

```java
class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = Integer.MAX_VALUE;
        int best = 0;
        for (int price : prices) {
            minPrice = Math.min(minPrice, price);
            best = Math.max(best, price - minPrice);
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.

## Unlimited transactions

When multiple transactions are allowed but positions cannot overlap, sum every positive day-to-day increase:

```java
class Solution {
    public long maxProfitUnlimited(int[] prices) {
        long profit = 0;
        for (int i = 1; i < prices.length; i++) {
            profit += Math.max(0, prices[i] - prices[i - 1]);
        }
        return profit;
    }
}
```

Time: `O(n)`; space: `O(1)`.
