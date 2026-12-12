# Largest Subarray with Sum Zero

## Problem

Return the length of the longest contiguous subarray whose sum is zero.

## Approach

Repeated prefix sums delimit zero-sum ranges. Store the first index of each prefix sum.

## Java solution

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int largestZeroSumSubarray(int[] a) {
        Map<Long, Integer> firstIndex = new HashMap<>();
        firstIndex.put(0L, -1);
        long sum = 0;
        int best = 0;
        for (int i = 0; i < a.length; i++) {
            sum += a[i];
            Integer first = firstIndex.putIfAbsent(sum, i);
            if (first != null) best = Math.max(best, i - first);
        }
        return best;
    }
}
```

Time: `O(n)` average; space: `O(n)`.
