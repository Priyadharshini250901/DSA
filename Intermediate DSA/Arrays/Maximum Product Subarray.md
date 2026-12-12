# Maximum Product Subarray

## Problem

Find the largest product of any non-empty contiguous subarray.

## Approach

Track both the maximum and minimum products ending at the current position. A negative value can swap their roles.

## Java solution

```java
class Solution {
    public long maxProduct(int[] a) {
        if (a.length == 0) throw new IllegalArgumentException("array must not be empty");
        long maxEnding = a[0];
        long minEnding = a[0];
        long best = a[0];
        for (int i = 1; i < a.length; i++) {
            long value = a[i];
            if (value < 0) {
                long temp = maxEnding;
                maxEnding = minEnding;
                minEnding = temp;
            }
            maxEnding = Math.max(value, maxEnding * value);
            minEnding = Math.min(value, minEnding * value);
            best = Math.max(best, maxEnding);
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
