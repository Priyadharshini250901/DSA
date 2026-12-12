# Maximum Sum After Partitioning

## Problem

Partition an integer array into contiguous groups of length at most `k`. Replace each group by its maximum value and return the largest possible sum.

## Approach

Dynamic programming computes the best score for every suffix. Try each permitted first-group length and extend the current maximum.

## Java solution

```java
class Solution {
    public long maxSumAfterPartitioning(int[] a, int k) {
        if (k <= 0) throw new IllegalArgumentException("k must be positive");
        long[] best = new long[a.length + 1];
        for (int start = a.length - 1; start >= 0; start--) {
            int max = Integer.MIN_VALUE;
            best[start] = Long.MIN_VALUE;
            for (int length = 1; length <= k && start + length <= a.length; length++) {
                max = Math.max(max, a[start + length - 1]);
                best[start] = Math.max(best[start],
                        (long) max * length + best[start + length]);
            }
        }
        return best[0];
    }
}
```

Time: `O(n*k)`; space: `O(n)`.
