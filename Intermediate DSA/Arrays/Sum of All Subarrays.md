# Sum of All Subarrays

## Problem

Return the sum of the sums of every non-empty contiguous subarray.

## Approach

The value at index `i` appears in `(i+1)*(n-i)` subarrays. Sum each value multiplied by this contribution count.

## Java solution

```java
class Solution {
    public long sumOfAllSubarrays(int[] a) {
        long total = 0;
        for (int i = 0; i < a.length; i++) {
            total += (long) a[i] * (i + 1) * (a.length - i);
        }
        return total;
    }
}
```

Time: `O(n)`; space: `O(1)`.
