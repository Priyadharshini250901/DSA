# Noble Integer

## Problem

Find whether an array contains a value `x` such that exactly `x` array elements are strictly greater than `x`.

## Approach

Sort the array and inspect each distinct value. At index `i`, the number of greater values is `n-i-1`.

## Java solution

```java
import java.util.Arrays;

class Solution {
    public boolean hasNobleInteger(int[] a) {
        Arrays.sort(a);
        for (int i = 0; i < a.length; i++) {
            if (i + 1 < a.length && a[i] == a[i + 1]) continue;
            if (a[i] == a.length - i - 1) return true;
        }
        return false;
    }
}
```

Time: `O(n log n)`; space: depends on sorting.
