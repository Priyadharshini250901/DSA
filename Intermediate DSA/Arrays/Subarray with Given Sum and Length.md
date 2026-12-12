# Subarray with Given Sum and Length

## Problem

Determine whether a contiguous subarray of exactly `k` elements sums to `target`.

## Approach

Compute the first window sum, then slide one element at a time by subtracting the outgoing value and adding the incoming value.

## Java solution

```java
class Solution {
    public boolean hasSubarray(int[] a, int k, long target) {
        if (k <= 0 || k > a.length) return false;
        long sum = 0;
        for (int i = 0; i < k; i++) sum += a[i];
        if (sum == target) return true;
        for (int right = k; right < a.length; right++) {
            sum += (long) a[right] - a[right - k];
            if (sum == target) return true;
        }
        return false;
    }
}
```

Time: `O(n)`; space: `O(1)`.
