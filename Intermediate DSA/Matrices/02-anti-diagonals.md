# Anti-Diagonals

## Problem
Group the elements of a matrix by anti-diagonal, where each group has the same `row + column` index.

## Approach
Visit sums from `0` through `rows + columns - 2`. For each sum, enumerate valid row indices in descending order; the column is `sum - row`.

## Java Solution
```java
import java.util.ArrayList;
import java.util.List;

class AntiDiagonals {
    static List<List<Integer>> group(int[][] matrix) {
        if (matrix == null) throw new IllegalArgumentException("Matrix must not be null");
        int rows = matrix.length;
        if (rows > 0 && matrix[0] == null)
            throw new IllegalArgumentException("Matrix must be rectangular");
        int cols = rows == 0 ? 0 : matrix[0].length;
        for (int[] row : matrix)
            if (row == null || row.length != cols)
                throw new IllegalArgumentException("Matrix must be rectangular");

        List<List<Integer>> result = new ArrayList<>();
        for (int sum = 0; rows > 0 && cols > 0 && sum <= rows + cols - 2; sum++) {
            List<Integer> diagonal = new ArrayList<>();
            int firstRow = Math.min(sum, rows - 1);
            int lastRow = Math.max(0, sum - (cols - 1));
            for (int r = lastRow; r <= firstRow; r++)
                diagonal.add(matrix[r][sum - r]);
            result.add(diagonal);
        }
        return result;
    }
}
```

Example: `[[1, 2, 3], [4, 5, 6]]` gives `[[1], [2, 4], [3, 5], [6]]`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(rows × columns)` for the result.
