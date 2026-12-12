# Set Matrix Zeroes

## Problem
If a cell is zero, set every cell in its row and column to zero, in place.

## Approach
Use the first row and first column as marker storage. Record separately whether either was originally zero, then mark and zero the remaining cells.

## Java Solution
```java
class SetMatrixZeroes {
    static void setZeroes(int[][] matrix) {
        if (matrix == null) throw new IllegalArgumentException("Matrix must not be null");
        int rows = matrix.length;
        if (rows == 0) return;
        if (matrix[0] == null) throw new IllegalArgumentException("Matrix must be rectangular");
        int cols = matrix[0].length;
        for (int[] row : matrix)
            if (row == null || row.length != cols)
                throw new IllegalArgumentException("Matrix must be rectangular");
        if (cols == 0) return;

        boolean zeroFirstRow = false, zeroFirstColumn = false;
        for (int c = 0; c < cols; c++) zeroFirstRow |= matrix[0][c] == 0;
        for (int r = 0; r < rows; r++) zeroFirstColumn |= matrix[r][0] == 0;

        for (int r = 1; r < rows; r++)
            for (int c = 1; c < cols; c++)
                if (matrix[r][c] == 0) {
                    matrix[r][0] = 0;
                    matrix[0][c] = 0;
                }
        for (int r = 1; r < rows; r++)
            for (int c = 1; c < cols; c++)
                if (matrix[r][0] == 0 || matrix[0][c] == 0) matrix[r][c] = 0;

        if (zeroFirstRow)
            for (int c = 0; c < cols; c++) matrix[0][c] = 0;
        if (zeroFirstColumn)
            for (int r = 0; r < rows; r++) matrix[r][0] = 0;
    }
}
```

Example: `[[1, 1, 1], [1, 0, 1]]` becomes `[[1, 0, 1], [0, 0, 0]]`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(1)`.
