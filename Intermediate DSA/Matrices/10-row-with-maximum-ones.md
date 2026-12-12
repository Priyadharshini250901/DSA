# Row with Maximum Ones

## Problem
Given a binary matrix whose rows are sorted in non-decreasing order, return the index of the row with the most ones. Return `-1` if there are no ones.

## Approach
Binary-search each row for its first `1`. The row with the smallest such column has the most ones; strict comparison preserves the first row on ties.

## C# solution
```csharp
using System;

class RowWithMaximumOnes {
    static int findRow(int[][] matrix) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null");
        int rows = matrix.Length;
        if (rows > 0 && matrix[0] == null)
            throw new ArgumentException("Matrix must be rectangular");
        int cols = rows == 0 ? 0 : matrix[0].Length;
        foreach (int[] row  in matrix)
            if (row == null || row.Length != cols)
                throw new ArgumentException("Matrix must be rectangular");

        int bestRow = -1, bestFirstOne = cols;
        for (int r = 0; r < rows; r++) {
            int low = 0, high = cols;
            while (low < high) {
                int mid = low + (high - low) / 2;
                if (matrix[r][mid] == 1) high = mid;
                else low = mid + 1;
            }
            if (low < bestFirstOne) {
                bestFirstOne = low;
                bestRow = r;
            }
        }
        return bestRow;
    }
}
```

Example: `[[0, 0, 1], [0, 1, 1], [0, 0, 0]]` returns row index `1`.

## Complexity
- Time: `O(rows × log(columns))`
- Extra space: `O(1)`.
