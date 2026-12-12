# Scalar Product of a Matrix

## Problem
Given a matrix and a scalar, return a new matrix in which each element is multiplied by that scalar.

## Approach
Multiply each element independently. The result uses `long` values to reduce overflow risk compared with `int`.

## C# solution
```csharp
using System;

class ScalarMatrixProduct {
    static long[][] multiply(int[][] matrix, long scalar) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null");
        if (matrix.Length > 0 && matrix[0] == null)
            throw new ArgumentException("Matrix must be rectangular");
        int cols = matrix.Length == 0 ? 0 : matrix[0].Length;
        foreach (int[] row  in matrix)
            if (row == null || row.Length != cols)
                throw new ArgumentException("Matrix must be rectangular");

        long[][] result = new long[matrix.Length][];
        for (int r = 0; r < matrix.Length; r++) {
            result[r] = new long[cols];
            for (int c = 0; c < cols; c++)
                result[r][c] = (long) matrix[r][c] * scalar;
        }
        return result;
    }
}
```

Example: scalar `3` and matrix `[[1, -2]]` produce `[[3, -6]]`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(rows × columns)` for the result.
