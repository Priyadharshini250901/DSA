# Kth Smallest Element

## Problem

Return the `k`th smallest element, counting duplicates.

## Approach

Sort a copy to preserve the input array, then read the element at index `k-1`.

## Java solution

```java
import java.util.Arrays;

class Solution {
    public int kthSmallest(int[] values, int k) {
        if (k < 1 || k > values.length) {
            throw new IllegalArgumentException("k must be between 1 and array length");
        }
        int[] sorted = values.clone();
        Arrays.sort(sorted);
        return sorted[k - 1];
    }
}
```

Time: `O(n log n)`; space: `O(n)`.
