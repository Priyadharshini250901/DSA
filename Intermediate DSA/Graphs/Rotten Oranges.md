# Rotten Oranges

**Problem.** In a grid, `0` is empty, `1` is fresh, and `2` is rotten. Each minute, rot spreads to fresh oranges in four adjacent cells. Return the minutes until no fresh oranges remain, or `-1` if some can never rot.

**Approach.** Start a multi-source BFS from every rotten orange and process one queue layer per minute.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int OrangesRotting(int[][] grid)
    {
        if (grid == null || grid.Length == 0) return 0;
        int rows = grid.Length, cols = grid[0].Length, fresh = 0, minutes = 0;
        var q = new Queue<(int R, int C)>();
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                if (grid[r][c] == 2) q.Enqueue((r, c)); else if (grid[r][c] == 1) fresh++;
        int[] dr = { 1, -1, 0, 0 }, dc = { 0, 0, 1, -1 };
        while (q.Count > 0 && fresh > 0)
        {
            int level = q.Count; minutes++;
            for (int i = 0; i < level; i++)
            {
                var (r, c) = q.Dequeue();
                for (int d = 0; d < 4; d++)
                {
                    int nr = r + dr[d], nc = c + dc[d];
                    if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || grid[nr][nc] != 1) continue;
                    grid[nr][nc] = 2; fresh--; q.Enqueue((nr, nc));
                }
            }
        }
        return fresh == 0 ? minutes : -1;
    }
}
```

**Complexity:** `O(RC)` time and `O(RC)` queue space.
