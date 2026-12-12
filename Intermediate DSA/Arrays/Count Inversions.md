# Count Inversions

## Problem

Count pairs `(i, j)` where `i < j` and `a[i] > a[j]`.

## Approach

Merge sort counts cross-inversions whenever a right-half value is placed before remaining values in the left half.

## Java solution

```java
class Solution {
    public long countInversions(int[] values) {
        int[] a = values.clone();
        int[] temp = new int[a.length];
        return sortAndCount(a, temp, 0, a.length);
    }

    private long sortAndCount(int[] a, int[] temp, int left, int right) {
        if (right - left < 2) return 0;
        int mid = left + (right - left) / 2;
        long count = sortAndCount(a, temp, left, mid)
                   + sortAndCount(a, temp, mid, right);
        int i = left, j = mid, out = left;
        while (i < mid && j < right) {
            if (a[i] <= a[j]) temp[out++] = a[i++];
            else {
                temp[out++] = a[j++];
                count += mid - i;
            }
        }
        while (i < mid) temp[out++] = a[i++];
        while (j < right) temp[out++] = a[j++];
        System.arraycopy(temp, left, a, left, right - left);
        return count;
    }
}
```

Time: `O(n log n)`; space: `O(n)`.
