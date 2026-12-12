# Sum of All Submatrices

## Problem
Compute the sum of the elements over every contiguous rectangular submatrix.

## Approach
An element at `(r, c)` appears in `(r + 1)(rows - r)(c + 1)(columns - c)` submatrices. Multiply its value by that contribution and add it once.

## Java Solution
```java
class SumOfAllSubmatrices {
    static long sumOfAll(int[][] matrix) {
        if (matrix == null) throw new IllegalArgumentException("Matrix must not be null");
        int rows = matrix.length;
        if (rows > 0 && matrix[0] == null)
            throw new IllegalArgumentException("Matrix must be rectangular");
        int cols = rows == 0 ? 0 : matrix[0].length;
        for (int[] row : matrix)
            if (row == null || row.length != cols)
                throw new IllegalArgumentException("Matrix must be rectangular");

        long total = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                long occurrences = (long) (r + 1) * (rows - r) * (c + 1) * (cols - c);
                total += matrix[r][c] * occurrences;
            }
        }
        return total;
    }
}
```

Example: `[[1, 2], [3, 4]]` has total submatrix sum `40`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(1)`.
