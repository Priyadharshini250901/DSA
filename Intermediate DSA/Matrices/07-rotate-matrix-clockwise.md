# Rotate a Matrix 90 Degrees Clockwise

## Problem
Return a matrix rotated 90 degrees clockwise. Rectangular input is supported.

## Approach
Map source cell `(r, c)` to result cell `(c, rows - 1 - r)`. The returned dimensions are `columns × rows`.

## C# solution
```csharp
using System;

class RotateMatrixClockwise {
    static int[][] rotate(int[][] matrix) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null");
        int rows = matrix.Length;
        if (rows > 0 && matrix[0] == null)
            throw new ArgumentException("Matrix must be rectangular");
        int cols = rows == 0 ? 0 : matrix[0].Length;
        foreach (int[] row  in matrix)
            if (row == null || row.Length != cols)
                throw new ArgumentException("Matrix must be rectangular");

        int[][] rotated = new int[cols][];
        for (int c = 0; c < cols; c++) rotated[c] = new int[rows];
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                rotated[c][rows - 1 - r] = matrix[r][c];
        return rotated;
    }
}
```

Example: `[[1, 2, 3], [4, 5, 6]]` becomes `[[4, 1], [5, 2], [6, 3]]`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(rows × columns)` for the rotated matrix.
