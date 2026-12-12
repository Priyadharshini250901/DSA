# Smallest Subarray Containing the Array Minimum and Maximum

## Problem

Return the length of the shortest contiguous subarray that contains at least one occurrence of both the global minimum and global maximum.

## Java solution

```java
class Solution {
    public int smallestLength(int[] a) {
        if (a.length == 0) return 0;
        int min = a[0], max = a[0];
        for (int value : a) {
            min = Math.min(min, value);
            max = Math.max(max, value);
        }
        if (min == max) return 1;

        int lastMin = -1, lastMax = -1, best = a.length;
        for (int i = 0; i < a.length; i++) {
            if (a[i] == min) {
                lastMin = i;
                if (lastMax >= 0) best = Math.min(best, i - lastMax + 1);
            }
            if (a[i] == max) {
                lastMax = i;
                if (lastMin >= 0) best = Math.min(best, i - lastMin + 1);
            }
        }
        return best;
    }
}
```

Time: `O(n)`; space: `O(1)`.
