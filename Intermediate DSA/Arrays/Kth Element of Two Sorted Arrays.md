# Kth Element of Two Sorted Arrays

## Problem

Return the `k`th smallest element in the combined sorted order of two sorted arrays, using one-based `k`.

## Approach

Binary-search a partition in the shorter array, using the same partition invariant as the median-of-two-sorted-arrays problem.

## Java solution

```java
class Solution {
    public int kthElement(int[] a, int[] b, int k) {
        if (a.length > b.length) return kthElement(b, a, k);
        if (k < 1 || k > a.length + b.length) {
            throw new IllegalArgumentException("k is out of range");
        }
        int low = Math.max(0, k - b.length);
        int high = Math.min(k, a.length);
        while (low <= high) {
            int cutA = low + (high - low) / 2;
            int cutB = k - cutA;
            int leftA = cutA == 0 ? Integer.MIN_VALUE : a[cutA - 1];
            int rightA = cutA == a.length ? Integer.MAX_VALUE : a[cutA];
            int leftB = cutB == 0 ? Integer.MIN_VALUE : b[cutB - 1];
            int rightB = cutB == b.length ? Integer.MAX_VALUE : b[cutB];
            if (leftA <= rightB && leftB <= rightA) return Math.max(leftA, leftB);
            if (leftA > rightB) high = cutA - 1;
            else low = cutA + 1;
        }
        throw new IllegalArgumentException("inputs must be sorted");
    }
}
```

Time: `O(log(min(n,m)))`; space: `O(1)`.
