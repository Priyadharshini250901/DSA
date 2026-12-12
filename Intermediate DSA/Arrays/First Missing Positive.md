# First Missing Positive

## Problem

Return the smallest positive integer absent from an unsorted integer array.

## Approach

Place each value `v` in position `v-1` when it falls in `[1,n]`. The first index not containing `i+1` gives the answer.

## Java solution

```java
class Solution {
    public int firstMissingPositive(int[] a) {
        int n = a.length;
        for (int i = 0; i < n; i++) {
            while (a[i] >= 1 && a[i] <= n && a[a[i] - 1] != a[i]) {
                int target = a[i] - 1;
                int temp = a[i];
                a[i] = a[target];
                a[target] = temp;
            }
        }
        for (int i = 0; i < n; i++) {
            if (a[i] != i + 1) return i + 1;
        }
        return n + 1;
    }
}
```

Time: `O(n)`; space: `O(1)`. The array is modified.
