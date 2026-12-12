# Count Subarrays with Sum K

## Problem

Count contiguous subarrays whose sum equals `k`, including arrays with negative values.

## Approach

For each prefix sum, add the number of earlier prefix sums equal to `sum-k`.

## Java solution

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public long countSubarrays(int[] a, long k) {
        Map<Long, Long> frequency = new HashMap<>();
        frequency.put(0L, 1L);
        long sum = 0;
        long count = 0;
        for (int value : a) {
            sum += value;
            count += frequency.getOrDefault(sum - k, 0L);
            frequency.merge(sum, 1L, Long::sum);
        }
        return count;
    }
}
```

Time: `O(n)` average; space: `O(n)`.
