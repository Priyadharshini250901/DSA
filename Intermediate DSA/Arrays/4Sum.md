# 4Sum

## Problem

Return all unique quadruplets whose values sum to a target.

## Approach

Sort the array, fix two values, then use two pointers for the remaining pair. Skip duplicates at all levels.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class FourSum {
    public List<int[]> find(int[] input, long target) {
        int[] values = (int[])input.Clone();
        Array.Sort(values);
        List<int[]> result = new List<int[]>();
        for (int i = 0; i < values.Length - 3; i++) {
            if (i > 0 && values[i] == values[i - 1]) continue;
            for (int j = i + 1; j < values.Length - 2; j++) {
                if (j > i + 1 && values[j] == values[j - 1]) continue;
                int left = j + 1, right = values.Length - 1;
                while (left < right) {
                    long sum = (long)values[i] + values[j] + values[left] + values[right];
                    if (sum == target) {
                        result.Add(new int[] { values[i], values[j], values[left], values[right] });
                        int leftValue = values[left], rightValue = values[right];
                        while (left < right && values[left] == leftValue) left++;
                        while (left < right && values[right] == rightValue) right--;
                    } else if (sum < target) left++;
                    else right--;
                }
            }
        }
        return result;
    }
}
```

## Complexity

- Time: `O(n³)`.
- Extra space: `O(n)` for the sorted copy, excluding output.
