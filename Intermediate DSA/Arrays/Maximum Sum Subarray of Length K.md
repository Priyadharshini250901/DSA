# Maximum Sum Subarray of Length K

## Problem

Return the maximum sum among all contiguous subarrays of length `k`.

## Java solution

```java
class Solution {
    public long maxSumLengthK(int[] a, int k) {
        if (k <= 0 || k > a.length) {
            throw new IllegalArgumentException("k must be between 1 and array length");
        }
        long sum = 0;
        for (int i = 0; i < k; i++) sum += a[i];
        long best = sum;
        for (int right = k; right < a.length; right++) {
            sum += a[right] - a[right - k];
            best = Math.max(best, sum);
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
