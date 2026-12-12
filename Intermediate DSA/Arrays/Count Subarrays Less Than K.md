# Count Subarrays with Sum Less Than K

## Problem

Count contiguous subarrays whose sum is strictly less than `k`. This sliding-window solution assumes all array values are non-negative.

## Approach

Expand the right end while maintaining a sum. For each right endpoint, every start from `left` through `right` is valid.

## Java solution

```java
class Solution {
    public long countSubarraysLessThanK(int[] a, long k) {
        long count = 0;
        long sum = 0;
        int left = 0;
        for (int right = 0; right < a.length; right++) {
            if (a[right] < 0) {
                throw new IllegalArgumentException("array must be non-negative");
            }
            sum += a[right];
            while (left <= right && sum >= k) {
                sum -= a[left++];
            }
            count += right - left + 1L;
        }
        return count;
    }
}
```

Time: `O(n)`; space: `O(1)`.
