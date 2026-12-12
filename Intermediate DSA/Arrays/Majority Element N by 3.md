# Elements Appearing More Than N/3 Times

## Problem

Return all values that occur more than `n/3` times. There can be at most two such values.

## Approach

Use the extended Boyer-Moore majority vote algorithm to find at most two candidates, then verify their actual frequencies.

## Java solution

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<Integer> majorityElements(int[] a) {
        int first = 0, second = 1;
        int countFirst = 0, countSecond = 0;
        for (int value : a) {
            if (value == first) countFirst++;
            else if (value == second) countSecond++;
            else if (countFirst == 0) {
                first = value;
                countFirst = 1;
            } else if (countSecond == 0) {
                second = value;
                countSecond = 1;
            } else {
                countFirst--;
                countSecond--;
            }
        }

        countFirst = 0;
        countSecond = 0;
        for (int value : a) {
            if (value == first) countFirst++;
            else if (value == second) countSecond++;
        }
        List<Integer> result = new ArrayList<>();
        if (countFirst > a.length / 3) result.add(first);
        if (countSecond > a.length / 3) result.add(second);
        return result;
    }
}
```

Time: `O(n)`; space: `O(1)` excluding the result.
