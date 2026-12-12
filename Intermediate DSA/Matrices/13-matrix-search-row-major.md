# Search a Row-Major Sorted Matrix

## Problem

Search a matrix whose rows are sorted and whose first value in each row is greater than the last value in the previous row. Return whether the target occurs.

This differs from the existing row-and-column sorted matrix question.

## Approach

Treat all entries as one sorted array and binary-search by converting each flat index to a row and column.

## C# solution

```csharp
using System;

class MatrixSearchRowMajor {
    public bool contains(int[][] matrix, int target) {
        if (matrix == null) throw new ArgumentException("Matrix must not be null.");
        int rows = matrix.Length;
        if (rows > 0 && matrix[0] == null)
            throw new ArgumentException("Matrix must be rectangular.");
        int columns = rows == 0 ? 0 : matrix[0].Length;
        foreach (int[] row in matrix)
            if (row == null || row.Length != columns)
                throw new ArgumentException("Matrix must be rectangular.");

        int left = 0, right = rows * columns - 1;
        while (left <= right) {
            int middle = left + (right - left) / 2;
            int value = matrix[middle / columns][middle % columns];
            if (value == target) return true;
            if (value < target) left = middle + 1;
            else right = middle - 1;
        }
        return false;
    }
}
```

## Complexity

- Time: `O(log(rows × columns))`.
- Extra space: `O(1)`.
