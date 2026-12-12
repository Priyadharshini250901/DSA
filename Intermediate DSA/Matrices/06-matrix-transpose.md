# Matrix Transpose

## Problem
Return the transpose of a matrix: rows become columns and columns become rows.

## Approach
For every source cell `(r, c)`, assign it to result cell `(c, r)`. This works for rectangular matrices.

## C# solution
```csharp
using System;

class MatrixTranspose {
    static int[][] transpose(int[][] matrix) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null");
        int rows = matrix.Length;
        if (rows > 0 && matrix[0] == null)
            throw new ArgumentException("Matrix must be rectangular");
        int cols = rows == 0 ? 0 : matrix[0].Length;
        foreach (int[] row  in matrix)
            if (row == null || row.Length != cols)
                throw new ArgumentException("Matrix must be rectangular");

        int[][] result = new int[cols][];
        for (int c = 0; c < cols; c++) result[c] = new int[rows];
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++) result[c][r] = matrix[r][c];
        return result;
    }
}
```

Example: `[[1, 2, 3], [4, 5, 6]]` becomes `[[1, 4], [2, 5], [3, 6]]`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(rows × columns)` for the result.
