# Merge Overlapping Intervals

## Problem

Merge all overlapping intervals and return the merged intervals sorted by start.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class Solution {
    public int[][] merge(int[][] intervals) {
        if (intervals.Length == 0) return Array.Empty<int[]>();
        int[][] sorted = (int[][])intervals.Clone();
        Array.Sort(sorted, (a, b) => a[0].CompareTo(b[0]));

        List<int[]> merged = new();
        int start = sorted[0][0];
        int end = sorted[0][1];
        for (int i = 1; i < sorted.Length; i++) {
            if (sorted[i][0] <= end) {
                end = Math.Max(end, sorted[i][1]);
            } else {
                merged.Add(new int[] {start, end});
                start = sorted[i][0];
                end = sorted[i][1];
            }
        }
        merged.Add(new int[] {start, end});
        return merged.ToArray();
    }
}
```

Time: `O(n log n)`; space: `O(n)`.
