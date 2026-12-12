# H-Index

## Problem

Given citation counts, find the largest `h` such that at least `h` papers have `h` or more citations.

## Approach

Sort counts and find the first position where the remaining paper count is no larger than the current citation count.

## Java solution

```java
import java.util.Arrays;

class Solution {
    public int hIndex(int[] citations) {
        Arrays.sort(citations);
        int n = citations.length;
        for (int i = 0; i < n; i++) {
            int papers = n - i;
            if (citations[i] >= papers) return papers;
        }
        return 0;
    }
}
```

Time: `O(n log n)`; space: depends on the sorting implementation.
