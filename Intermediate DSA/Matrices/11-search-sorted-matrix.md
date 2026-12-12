# Search a Row-and-Column Sorted Matrix

## Problem
Search a matrix in which every row and every column is sorted in ascending order. Return the matching coordinate or `{-1, -1}` if absent.

## Approach
Start at the top-right. If the current value is too large, move left; if too small, move down. Each move eliminates a row or column.

## C# solution
```csharp
using System;

class SearchSortedMatrix {
    // Returns {row, column}; duplicate values may produce any matching coordinate.
    static int[] search(int[][] matrix, int target) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null");
        int rows = matrix.Length;
        if (rows > 0 && matrix[0] == null)
            throw new ArgumentException("Matrix must be rectangular");
        int cols = rows == 0 ? 0 : matrix[0].Length;
        foreach (int[] row  in matrix)
            if (row == null || row.Length != cols)
                throw new ArgumentException("Matrix must be rectangular");

        int r = 0, c = cols - 1;
        while (r < rows && c >= 0) {
            if (matrix[r][c] == target) return new int[] { r, c };
            if (matrix[r][c] > target) c--;
            else r++;
        }
        return new int[] { -1, -1 };
    }
}
```

Example: in `[[1, 4, 7], [2, 5, 8], [3, 6, 9]]`, searching for `6` returns `{2, 1}`.

## Complexity
- Time: `O(rows + columns)`
- Extra space: `O(1)` apart from the coordinate result.
