# Binary Matrix with at most K 1s

**Problem.** For each query center `(row, column)` in a binary matrix, find the largest odd-sided square centered there that contains at most `K` ones. Return zero if no such square fits.

**Approach.** Build a two-dimensional prefix sum. Binary-search the square's radius; each candidate's number of ones is then obtained in constant time.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public List<int> LargestSquares(
        int[,] matrix,
        int maxOnes,
        IList<(int Row, int Column)> queries)
    {
        if (matrix == null) throw new ArgumentNullException(nameof(matrix));
        if (queries == null) throw new ArgumentNullException(nameof(queries));

        int rows = matrix.GetLength(0), columns = matrix.GetLength(1);
        var prefix = new int[rows + 1, columns + 1];
        for (int row = 0; row < rows; row++)
        {
            for (int column = 0; column < columns; column++)
            {
                prefix[row + 1, column + 1] = matrix[row, column]
                    + prefix[row, column + 1]
                    + prefix[row + 1, column]
                    - prefix[row, column];
            }
        }

        var answers = new List<int>(queries.Count);
        foreach (var query in queries)
        {
            int row = query.Row, column = query.Column;
            if (row < 0 || row >= rows || column < 0 || column >= columns)
                throw new ArgumentOutOfRangeException(nameof(queries));

            int high = Math.Min(
                Math.Min(row, rows - 1 - row),
                Math.Min(column, columns - 1 - column));
            int low = 0, bestRadius = -1;
            while (low <= high)
            {
                int radius = low + (high - low) / 2;
                int ones = RectangleSum(
                    prefix,
                    row - radius,
                    column - radius,
                    row + radius,
                    column + radius);

                if (ones <= maxOnes)
                {
                    bestRadius = radius;
                    low = radius + 1;
                }
                else
                {
                    high = radius - 1;
                }
            }

            answers.Add(bestRadius < 0 ? 0 : 2 * bestRadius + 1);
        }
        return answers;
    }

    private int RectangleSum(int[,] prefix, int top, int left, int bottom, int right)
    {
        return prefix[bottom + 1, right + 1]
            - prefix[top, right + 1]
            - prefix[bottom + 1, left]
            + prefix[top, left];
    }
}
```

**Complexity:** `O(RC + Q log(min(R, C)))` time and `O(RC)` extra space.
