# Maximum Subarray Sum

## Problem

Find the maximum sum of any non-empty contiguous subarray.

## Approach

Kadane's algorithm compares extending the current subarray with starting a new one at each element.

## Java solution

```java
class Solution {
    public long maxSubarraySum(int[] a) {
        if (a.length == 0) throw new IllegalArgumentException("array must not be empty");
        long current = a[0];
        long best = a[0];
        for (int i = 1; i < a.length; i++) {
            current = Math.max(a[i], current + a[i]);
            best = Math.max(best, current);
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
