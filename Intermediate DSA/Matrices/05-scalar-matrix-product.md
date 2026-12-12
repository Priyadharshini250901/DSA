# Scalar Product of a Matrix

## Problem
Given a matrix and a scalar, return a new matrix in which each element is multiplied by that scalar.

## Approach
Multiply each element independently. The result uses `long` values to reduce overflow risk compared with `int`.

## Java Solution
```java
class ScalarMatrixProduct {
    static long[][] multiply(int[][] matrix, long scalar) {
        if (matrix == null) throw new IllegalArgumentException("Matrix must not be null");
        if (matrix.length > 0 && matrix[0] == null)
            throw new IllegalArgumentException("Matrix must be rectangular");
        int cols = matrix.length == 0 ? 0 : matrix[0].length;
        for (int[] row : matrix)
            if (row == null || row.length != cols)
                throw new IllegalArgumentException("Matrix must be rectangular");

        long[][] result = new long[matrix.length][cols];
        for (int r = 0; r < matrix.length; r++)
            for (int c = 0; c < cols; c++)
                result[r][c] = (long) matrix[r][c] * scalar;
        return result;
    }
}
```

Example: scalar `3` and matrix `[[1, -2]]` produce `[[3, -6]]`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(rows × columns)` for the result.
