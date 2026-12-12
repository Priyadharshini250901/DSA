# Find a Peak Element in a Matrix

## Problem

Return a cell that is at least as large as each of its existing horizontal and vertical neighbors. Return `{-1, -1}` for an empty matrix.

## Approach

Binary-search columns. Find the maximum in the middle column; if a horizontal neighbor is larger, continue toward that neighbor. Otherwise the column maximum is a peak.

## C# solution

```csharp
using System;

class MatrixPeak {
    public int[] findPeak(int[][] matrix) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null.");
        int rows = matrix.Length;
        if (rows == 0) return new int[] { -1, -1 };
        if (matrix[0] == null) throw new ArgumentException("Matrix must be rectangular.");
        int columns = matrix[0].Length;
        if (columns == 0) return new int[] { -1, -1 };
        foreach (int[] row in matrix)
            if (row == null || row.Length != columns)
                throw new ArgumentException("Matrix must be rectangular.");

        int left = 0, right = columns - 1;
        while (left <= right) {
            int column = left + (right - left) / 2;
            int row = 0;
            for (int r = 1; r < rows; r++)
                if (matrix[r][column] > matrix[row][column]) row = r;

            if (column > 0 && matrix[row][column - 1] > matrix[row][column])
                right = column - 1;
            else if (column + 1 < columns && matrix[row][column + 1] > matrix[row][column])
                left = column + 1;
            else
                return new int[] { row, column };
        }
        return new int[] { -1, -1 };
    }
}
```

## Complexity

- Time: `O(rows × log(columns))`.
- Extra space: `O(1)`.
