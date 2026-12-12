# Primary and Secondary Diagonal Sums

## Problem
Find the primary (top-left to bottom-right) and secondary (top-right to bottom-left) diagonal sums of a square matrix.

## Approach
Walk the diagonal index once. Return the two sums separately; for an odd-sized matrix, the center belongs to both diagonals.

## C# solution
```csharp
using System;

class DiagonalSums {
    // Returns {primarySum, secondarySum}.
    static long[] sums(int[][] matrix) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null");
        int n = matrix.Length;
        foreach (int[] row  in matrix)
            if (row == null || row.Length != n)
                throw new ArgumentException("Matrix must be square");

        long primary = 0, secondary = 0;
        for (int i = 0; i < n; i++) {
            primary += matrix[i][i];
            secondary += matrix[i][n - 1 - i];
        }
        return new long[] { primary, secondary };
    }
}
```

Example: `[[1, 2], [3, 4]]` gives primary sum `5` and secondary sum `5`.

## Complexity
- Time: `O(n)`
- Extra space: `O(1)` apart from the two-value result.
