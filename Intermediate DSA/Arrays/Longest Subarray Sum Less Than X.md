# Longest Subarray with Sum Less Than X

## Problem

For an array of non-negative values, return the maximum length of a contiguous subarray whose sum is strictly less than `x`.

## Approach

Expand a sliding window and shrink it from the left while its sum is at least `x`.

## Java solution

```java
class Solution {
    public int longestSubarrayLessThan(int[] a, long x) {
        int left = 0;
        int best = 0;
        long sum = 0;
        for (int right = 0; right < a.length; right++) {
            if (a[right] < 0) {
                throw new IllegalArgumentException("array must be non-negative");
            }
            sum += a[right];
            while (left <= right && sum >= x) sum -= a[left++];
            best = Math.max(best, right - left + 1);
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
