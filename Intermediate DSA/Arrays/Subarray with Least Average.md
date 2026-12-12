# Subarray with Least Average

## Problem

Return the starting index of the length-`k` subarray with the least average. If tied, return the earliest index.

## Approach

All windows have equal length, so minimize their sums with a sliding window instead of dividing each sum.

## Java solution

```java
class Solution {
    public int leastAverageStart(int[] a, int k) {
        if (k <= 0 || k > a.length) {
            throw new IllegalArgumentException("k must be between 1 and array length");
        }
        long sum = 0;
        for (int i = 0; i < k; i++) sum += a[i];
        long minSum = sum;
        int bestStart = 0;
        for (int right = k; right < a.length; right++) {
            sum += a[right] - a[right - k];
            if (sum < minSum) {
                minSum = sum;
                bestStart = right - k + 1;
            }
        }
        return bestStart;
    }
}
```

Time: `O(n)`; space: `O(1)`.
