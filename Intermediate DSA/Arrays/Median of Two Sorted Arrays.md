# Median of Two Sorted Arrays

## Problem

Return the median of two sorted arrays. The arrays may have different lengths and may be empty individually, but not both.

## Approach

Binary-search a partition in the shorter array. A valid partition has all values on the left no greater than values on the right.

## Java solution

```java
class Solution {
    public double findMedianSortedArrays(int[] a, int[] b) {
        if (a.length > b.length) return findMedianSortedArrays(b, a);
        if (a.length + b.length == 0) {
            throw new IllegalArgumentException("at least one value is required");
        }

        int low = 0, high = a.length;
        int half = (a.length + b.length + 1) / 2;
        while (low <= high) {
            int cutA = low + (high - low) / 2;
            int cutB = half - cutA;
            int leftA = cutA == 0 ? Integer.MIN_VALUE : a[cutA - 1];
            int rightA = cutA == a.length ? Integer.MAX_VALUE : a[cutA];
            int leftB = cutB == 0 ? Integer.MIN_VALUE : b[cutB - 1];
            int rightB = cutB == b.length ? Integer.MAX_VALUE : b[cutB];

            if (leftA <= rightB && leftB <= rightA) {
                if (((a.length + b.length) & 1) == 1) return Math.max(leftA, leftB);
                return ((long) Math.max(leftA, leftB) + Math.min(rightA, rightB)) / 2.0;
            }
            if (leftA > rightB) high = cutA - 1;
            else low = cutA + 1;
        }
        throw new IllegalArgumentException("inputs must be sorted");
    }
}
```

Time: `O(log(min(n,m)))`; space: `O(1)`.
