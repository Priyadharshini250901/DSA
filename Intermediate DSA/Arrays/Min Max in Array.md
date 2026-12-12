# Minimum and Maximum in an Array

## Problem

Return both the smallest and largest values in a non-empty array.

## Java solution

```java
class Solution {
    public int[] minMax(int[] a) {
        if (a.length == 0) throw new IllegalArgumentException("array must not be empty");
        int min = a[0];
        int max = a[0];
        for (int value : a) {
            min = Math.min(min, value);
            max = Math.max(max, value);
        }
        return new int[] {min, max};
    }
}
```

Time: `O(n)`; space: `O(1)`.
