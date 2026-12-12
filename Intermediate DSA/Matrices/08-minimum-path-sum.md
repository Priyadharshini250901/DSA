# Minimum Path Sum

## Problem
Find the minimum sum along a path from the top-left to the bottom-right of a non-empty grid, moving only right or down.

## Approach
Dynamic programming: the cheapest way to reach a cell is its value plus the cheaper of the top and left paths. Keep one row of `long` values; negative cell values are also supported.

## Java Solution
```java
class MinimumPathSum {
    static long minPathSum(int[][] grid) {
        if (grid == null || grid.length == 0 || grid[0] == null || grid[0].length == 0)
            throw new IllegalArgumentException("Grid must be non-empty");
        int rows = grid.length, cols = grid[0].length;
        for (int[] row : grid)
            if (row == null || row.length != cols)
                throw new IllegalArgumentException("Grid must be rectangular");

        long[] dp = new long[cols];
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (r == 0 && c == 0) dp[c] = grid[r][c];
                else if (r == 0) dp[c] = dp[c - 1] + grid[r][c];
                else if (c == 0) dp[c] += grid[r][c];
                else dp[c] = Math.min(dp[c], dp[c - 1]) + grid[r][c];
            }
        }
        return dp[cols - 1];
    }
}
```

Example: `[[1, 3, 1], [1, 5, 1], [4, 2, 1]]` has minimum path sum `7`.

## Complexity
- Time: `O(rows × columns)`
- Extra space: `O(columns)`.
