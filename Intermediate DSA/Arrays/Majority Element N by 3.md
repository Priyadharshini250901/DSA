# Elements Appearing More Than N/3 Times

## Problem

Return all values that occur more than `n/3` times. There can be at most two such values.

## Approach

Use the extended Boyer-Moore majority vote algorithm to find at most two candidates, then verify their actual frequencies.

## C# solution

```csharp
using System.Collections.Generic;

class Solution {
    public List<int> majorityElements(int[] a) {
        int first = 0, second = 1;
        int countFirst = 0, countSecond = 0;
        foreach (int value  in a) {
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
        foreach (int value  in a) {
            if (value == first) countFirst++;
            else if (value == second) countSecond++;
        }
        List<int> result = new();
        if (countFirst > a.Length / 3) result.Add(first);
        if (countSecond > a.Length / 3) result.Add(second);
        return result;
    }
}
```

Time: `O(n)`; space: `O(1)` excluding the result.
