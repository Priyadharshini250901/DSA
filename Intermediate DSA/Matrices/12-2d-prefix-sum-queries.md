# 2D Prefix-Sum Matrix Queries

## Problem

Given a rectangular integer matrix, preprocess it so the sum of any inclusive submatrix from `(top, left)` through `(bottom, right)` can be returned.

The source's example query for rows `2..4` and columns `1..3` has sum `8`.

## Approach

Build a padded prefix matrix where each entry stores the sum above and to the left. Inclusion-exclusion answers each rectangle query in constant time.

## C# solution

```csharp
using System;

class MatrixPrefixSum {
    private readonly long[,] prefix;
    private readonly int rows;
    private readonly int columns;

    public MatrixPrefixSum(int[][] matrix) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null.");
        rows = matrix.Length;
        if (rows > 0 && matrix[0] == null)
            throw new ArgumentException("Matrix must be rectangular.");
        columns = rows == 0 ? 0 : matrix[0].Length;
        prefix = new long[rows + 1, columns + 1];
        for (int r = 0; r < rows; r++) {
            if (matrix[r] == null || matrix[r].Length != columns)
                throw new ArgumentException("Matrix must be rectangular.");
            for (int c = 0; c < columns; c++) {
                prefix[r + 1, c + 1] = matrix[r][c] + prefix[r, c + 1]
                                     + prefix[r + 1, c] - prefix[r, c];
            }
        }
    }

    public long sumRegion(int top, int left, int bottom, int right) {
        if (top < 0 || left < 0 || bottom < top || right < left ||
            bottom >= rows || right >= columns)
            throw new ArgumentOutOfRangeException();
        return prefix[bottom + 1, right + 1] - prefix[top, right + 1]
             - prefix[bottom + 1, left] + prefix[top, left];
    }
}
```

## Complexity

- Preprocessing: `O(rows × columns)` time and space.
- Each query: `O(1)` time.
