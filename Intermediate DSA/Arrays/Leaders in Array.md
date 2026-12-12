# Leaders in an Array

## Problem

Return values that are greater than or equal to every value to their right. The rightmost element is always a leader.

## Approach

Scan from right to left while maintaining the maximum seen so far, then reverse the collected values to restore their original order.

## Java solution

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class Solution {
    public List<Integer> leaders(int[] a) {
        List<Integer> result = new ArrayList<>();
        int maxRight = Integer.MIN_VALUE;
        for (int i = a.length - 1; i >= 0; i--) {
            if (a[i] >= maxRight) {
                result.add(a[i]);
                maxRight = a[i];
            }
        }
        Collections.reverse(result);
        return result;
    }
}
```

Time: `O(n)`; auxiliary space: `O(1)` excluding the result.
