# Check Whether an Array Is a Subset

## Problem

Check whether every element in `b` occurs in `a`. Duplicates in `b` require matching multiplicities in `a`.

## Approach

Count values from the first array, then consume one occurrence for every value in the second.

## Java solution

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public boolean isSubset(int[] a, int[] b) {
        Map<Integer, Integer> counts = new HashMap<>();
        for (int value : a) counts.merge(value, 1, Integer::sum);

        for (int value : b) {
            int count = counts.getOrDefault(value, 0);
            if (count == 0) return false;
            counts.put(value, count - 1);
        }
        return true;
    }
}
```

Time: `O(n + m)` average; space: `O(u)`, where `u` is the number of distinct values in `a`.
