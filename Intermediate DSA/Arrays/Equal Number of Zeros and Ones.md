# Count Subarrays with Equal 0s and 1s

## Problem

Count contiguous subarrays in a binary array that contain equal numbers of zeroes and ones.

## Approach

Treat each `0` as `-1`. The valid subarrays are exactly the zero-sum subarrays, which can be counted with prefix-sum frequencies.

## Java solution

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public long countEqualZeroOne(int[] a) {
        Map<Integer, Long> frequency = new HashMap<>();
        frequency.put(0, 1L);
        int sum = 0;
        long count = 0;
        for (int value : a) {
            if (value != 0 && value != 1) {
                throw new IllegalArgumentException("array must be binary");
            }
            sum += (value == 0) ? -1 : 1;
            count += frequency.getOrDefault(sum, 0L);
            frequency.merge(sum, 1L, Long::sum);
        }
        return count;
    }
}
```

Time: `O(n)` average; space: `O(n)`.
