# Three Sum

## Problem

Return all unique triplets whose values sum to a target. The source also names the zero-sum version; use target `0` for that variant.

## Approach

Sort the values, fix each first element, and use two pointers to find matching pairs. Skip duplicates to avoid repeating triplets.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class ThreeSum {
    public List<int[]> find(int[] input, long target) {
        int[] values = (int[])input.Clone();
        Array.Sort(values);
        List<int[]> result = new List<int[]>();
        for (int i = 0; i < values.Length - 2; i++) {
            if (i > 0 && values[i] == values[i - 1]) continue;
            int left = i + 1, right = values.Length - 1;
            while (left < right) {
                long sum = (long)values[i] + values[left] + values[right];
                if (sum == target) {
                    result.Add(new int[] { values[i], values[left], values[right] });
                    int leftValue = values[left], rightValue = values[right];
                    while (left < right && values[left] == leftValue) left++;
                    while (left < right && values[right] == rightValue) right--;
                } else if (sum < target) left++;
                else right--;
            }
        }
        return result;
    }
}
```

## Complexity

- Time: `O(n²)`.
- Extra space: `O(n)` for the sorted copy, excluding output.
