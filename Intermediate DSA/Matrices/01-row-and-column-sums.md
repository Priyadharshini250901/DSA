# Row and Column Sums

## Problem
Given a rectangular integer matrix, compute the sum of every row and every column.

## Approach
Traverse each cell once and add it to its row and column totals. `long` totals reduce overflow risk.

## C# solution
```csharp
using System;

class RowAndColumnSums {
    static long[] rowSums(int[][] matrix) {
        int cols = columnCount(matrix);
        long[] sums = new long[matrix.Length];
        for (int r = 0; r < matrix.Length; r++)
            for (int c = 0; c < cols; c++) sums[r] += matrix[r][c];
        return sums;
    }

    static long[] columnSums(int[][] matrix) {
        int cols = columnCount(matrix);
        long[] sums = new long[cols];
        foreach (int[] row  in matrix)
            for (int c = 0; c < cols; c++) sums[c] += row[c];
        return sums;
    }

    private static int columnCount(int[][] matrix) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null");
        if (matrix.Length > 0 && matrix[0] == null)
            throw new ArgumentException("Matrix must be rectangular");
        int cols = matrix.Length == 0 ? 0 : matrix[0].Length;
        foreach (int[] row  in matrix)
            if (row == null || row.Length != cols)
                throw new ArgumentException("Matrix must be rectangular");
        return cols;
    }
}
```

Example: `[[1, 2], [3, 4]]` gives row sums `[3, 7]` and column sums `[4, 6]`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(rows)` or `O(columns)` for the returned sums.
