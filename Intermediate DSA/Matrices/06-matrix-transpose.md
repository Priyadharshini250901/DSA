# Matrix Transpose

## Problem
Return the transpose of a matrix: rows become columns and columns become rows.

## Approach
For every source cell `(r, c)`, assign it to result cell `(c, r)`. This works for rectangular matrices.

## Java Solution
```java
class MatrixTranspose {
    static int[][] transpose(int[][] matrix) {
        if (matrix == null) throw new IllegalArgumentException("Matrix must not be null");
        int rows = matrix.length;
        if (rows > 0 && matrix[0] == null)
            throw new IllegalArgumentException("Matrix must be rectangular");
        int cols = rows == 0 ? 0 : matrix[0].length;
        for (int[] row : matrix)
            if (row == null || row.length != cols)
                throw new IllegalArgumentException("Matrix must be rectangular");

        int[][] result = new int[cols][rows];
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
