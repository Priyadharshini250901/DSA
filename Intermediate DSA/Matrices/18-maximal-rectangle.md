# Maximal Rectangle in a Binary Matrix

## Problem

Given a rectangular binary character matrix, return the area of its largest rectangle containing only `'1'` cells.

## Approach

Treat every row as the base of a histogram. Update column heights and use a monotonic stack to find the largest histogram rectangle.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class MaximalRectangle {
    public int area(char[][] matrix) {
        if (matrix == null || matrix.Length == 0 || matrix[0] == null) return 0;
        int rows = matrix.Length, columns = matrix[0].Length;
        int[] heights = new int[columns];
        int best = 0;
        foreach (char[] row in matrix) {
            if (row == null || row.Length != columns)
                throw new ArgumentException("Matrix must be rectangular.");
            for (int c = 0; c < columns; c++) {
                if (row[c] == '1') heights[c]++;
                else if (row[c] == '0') heights[c] = 0;
                else throw new ArgumentException("Matrix values must be '0' or '1'.");
            }
            best = Math.Max(best, largestHistogram(heights));
        }
        return best;
    }

    private int largestHistogram(int[] heights) {
        Stack<int> stack = new Stack<int>();
        int best = 0;
        for (int i = 0; i <= heights.Length; i++) {
            int current = i == heights.Length ? 0 : heights[i];
            while (stack.Count > 0 && heights[stack.Peek()] > current) {
                int height = heights[stack.Pop()];
                int left = stack.Count == 0 ? 0 : stack.Peek() + 1;
                best = Math.Max(best, height * (i - left));
            }
            stack.Push(i);
        }
        return best;
    }
}
```

## Complexity

- Time: `O(rows × columns)`.
- Extra space: `O(columns)`.
