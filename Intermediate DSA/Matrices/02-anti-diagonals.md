# Anti-Diagonals

## Problem
Group the elements of a matrix by anti-diagonal, where each group has the same `row + column` index.

## Approach
Visit sums from `0` through `rows + columns - 2`. For each sum, enumerate valid row indices in descending order; the column is `sum - row`.

## C# solution
```csharp
using System;
using System.Collections.Generic;

class AntiDiagonals {
    static List<List<int>> group(int[][] matrix) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null");
        int rows = matrix.Length;
        if (rows > 0 && matrix[0] == null)
            throw new ArgumentException("Matrix must be rectangular");
        int cols = rows == 0 ? 0 : matrix[0].Length;
        foreach (int[] row  in matrix)
            if (row == null || row.Length != cols)
                throw new ArgumentException("Matrix must be rectangular");

        List<List<int>> result = new();
        for (int sum = 0; rows > 0 && cols > 0 && sum <= rows + cols - 2; sum++) {
            List<int> diagonal = new();
            int firstRow = Math.Min(sum, rows - 1);
            int lastRow = Math.Max(0, sum - (cols - 1));
            for (int r = lastRow; r <= firstRow; r++)
                diagonal.Add(matrix[r][sum - r]);
            result.Add(diagonal);
        }
        return result;
    }
}
```

Example: `[[1, 2, 3], [4, 5, 6]]` gives `[[1], [2, 4], [3, 5], [6]]`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(rows × columns)` for the result.
