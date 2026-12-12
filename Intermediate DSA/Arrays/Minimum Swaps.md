# Minimum Swaps to Bring Values at Most B Together

## Problem

Find the minimum number of arbitrary swaps required to group all values `<= b` into a contiguous window.

## Approach

The window size is the number of qualifying values. Slide a window of that size and minimize the number of non-qualifying values inside it.

## Java solution

```java
class Solution {
    public int minSwaps(int[] a, int b) {
        int window = 0;
        for (int value : a) if (value <= b) window++;
        if (window <= 1) return 0;

        int good = 0;
        for (int i = 0; i < window; i++) if (a[i] <= b) good++;
        int maxGood = good;
        for (int right = window; right < a.length; right++) {
            if (a[right - window] <= b) good--;
            if (a[right] <= b) good++;
            maxGood = Math.max(maxGood, good);
        }
        return window - maxGood;
    }
}
```

Time: `O(n)`; space: `O(1)`.
