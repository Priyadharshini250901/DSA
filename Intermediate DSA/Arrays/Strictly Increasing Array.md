# Minimum Changes to Make an Array Strictly Increasing

## Problem

In one operation, replace any array element with any integer. Return the minimum number of operations needed to make the array strictly increasing.

## Approach

Keep the longest strictly increasing subsequence unchanged and replace every other element.

## Java solution

```java
import java.util.Arrays;

class Solution {
    public int minOperations(int[] a) {
        int[] tails = new int[a.length];
        int size = 0;
        for (int value : a) {
            int index = Arrays.binarySearch(tails, 0, size, value);
            if (index < 0) index = -index - 1;
            tails[index] = value;
            if (index == size) size++;
        }
        return a.length - size;
    }
}
```

Time: `O(n log n)`; space: `O(n)`.
