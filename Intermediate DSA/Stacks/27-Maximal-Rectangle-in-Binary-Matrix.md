# Maximal Rectangle in a Binary Matrix

## Problem
Given a rectangular matrix of `0`s and `1`s, find the area of its largest all-`1` rectangle.

## Approach
Treat each row as the base of a histogram: accumulate consecutive one-heights column by column and solve each histogram with a monotonic stack.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class MaximalRectangle
{
    private static int HistogramArea(int[] heights)
    {
        int best = 0;
        var stack = new Stack<int>();
        for (int i = 0; i <= heights.Length; i++)
        {
            int h = i == heights.Length ? 0 : heights[i];
            while (stack.Count > 0 && heights[stack.Peek()] > h)
            {
                int height = heights[stack.Pop()];
                int left = stack.Count == 0 ? -1 : stack.Peek();
                best = Math.Max(best, height * (i - left - 1));
            }
            if (i < heights.Length) stack.Push(i);
        }
        return best;
    }

    public static int LargestArea(int[][] matrix)
    {
        if (matrix == null || matrix.Length == 0) return 0;
        int columns = matrix[0].Length, best = 0;
        int[] heights = new int[columns];
        foreach (int[] row in matrix)
        {
            for (int c = 0; c < columns; c++) heights[c] = row[c] == 0 ? 0 : heights[c] + 1;
            best = Math.Max(best, HistogramArea(heights));
        }
        return best;
    }
}
```

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(columns)`
