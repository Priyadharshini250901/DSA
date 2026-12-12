# Median of a Row-Wise Sorted Matrix

## Problem

Given a non-empty rectangular matrix with every row sorted in non-decreasing order, return the lower median of all entries.

## Approach

Binary-search the value range. For each midpoint, count entries no greater than it with an upper-bound search in every row.

## C# solution

```csharp
using System;

class MatrixMedian {
    public int find(int[][] matrix) {
        if (matrix == null || matrix.Length == 0 || matrix[0] == null ||
            matrix[0].Length == 0)
            throw new ArgumentException("Matrix must be non-empty.");
        int columns = matrix[0].Length;
        int low = int.MaxValue, high = int.MinValue;
        foreach (int[] row in matrix) {
            if (row == null || row.Length != columns)
                throw new ArgumentException("Matrix must be rectangular.");
            low = Math.Min(low, row[0]);
            high = Math.Max(high, row[columns - 1]);
        }

        long rank = ((long)matrix.Length * columns + 1) / 2;
        while (low < high) {
            int middle = (int)((long)low + ((long)high - low) / 2);
            long count = 0;
            foreach (int[] row in matrix) count += upperBound(row, middle);
            if (count < rank) low = middle + 1;
            else high = middle;
        }
        return low;
    }

    private int upperBound(int[] row, int target) {
        int left = 0, right = row.Length;
        while (left < right) {
            int middle = left + (right - left) / 2;
            if (row[middle] <= target) left = middle + 1;
            else right = middle;
        }
        return left;
    }
}
```

## Complexity

- Time: `O(rows × log(columns) × log(value range))`.
- Extra space: `O(1)`.
