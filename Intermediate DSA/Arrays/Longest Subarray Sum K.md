# Longest Subarray with Sum K

## Problem

Return the length of the longest contiguous subarray whose sum equals `k`. Values may be negative.

## Approach

Track prefix sums and remember the first index at which each sum occurs. If `sum-k` was seen, the range between that index and the current index sums to `k`.

## Java solution

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int longestSubarray(int[] a, long k) {
        Map<Long, Integer> firstIndex = new HashMap<>();
        firstIndex.put(0L, -1);
        long sum = 0;
        int best = 0;
        for (int i = 0; i < a.length; i++) {
            sum += a[i];
            Integer start = firstIndex.get(sum - k);
            if (start != null) best = Math.max(best, i - start);
            firstIndex.putIfAbsent(sum, i);
        }
        return best;
    }
}
```

Time: `O(n)` average; space: `O(n)`.
