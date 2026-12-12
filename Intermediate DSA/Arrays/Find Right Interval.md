# Find the Right Interval

## Problem

For each interval, return the index of the interval with the smallest start point greater than or equal to its end point. Return `-1` if none exists.

## Approach

Sort interval starts while retaining their original indices. Binary-search the first start not less than each interval's end.

## C# solution

```csharp
using System;

class RightInterval {
    public int[] find(int[][] intervals) {
        int n = intervals.Length;
        int[][] starts = new int[n][];
        for (int i = 0; i < n; i++) {
            if (intervals[i] == null || intervals[i].Length != 2)
                throw new ArgumentException("Each interval needs a start and end.");
            starts[i] = new int[] { intervals[i][0], i };
        }
        Array.Sort(starts, (a, b) => a[0].CompareTo(b[0]));
        int[] result = new int[n];
        for (int i = 0; i < n; i++) {
            int left = 0, right = n;
            while (left < right) {
                int middle = left + (right - left) / 2;
                if (starts[middle][0] < intervals[i][1]) left = middle + 1;
                else right = middle;
            }
            result[i] = left == n ? -1 : starts[left][1];
        }
        return result;
    }
}
```

## Complexity

- Time: `O(n log n)`.
- Extra space: `O(n)`.
