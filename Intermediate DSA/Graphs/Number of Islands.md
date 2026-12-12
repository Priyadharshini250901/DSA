# Number of Islands

**Problem.** Count four-directionally connected groups of land (`'1'`) in a character grid of land and water (`'0'`).

**Approach.** Scan cells; each unvisited land cell starts a flood fill for one island.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int NumIslands(char[][] grid)
    {
        if (grid == null || grid.Length == 0) return 0;
        int rows = grid.Length, cols = grid[0].Length, count = 0;
        var seen = new bool[rows, cols];
        int[] dr = { 1, -1, 0, 0 }, dc = { 0, 0, 1, -1 };
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
            {
                if (grid[r][c] != '1' || seen[r, c]) continue;
                count++; var q = new Queue<(int R, int C)>(); q.Enqueue((r, c)); seen[r, c] = true;
                while (q.Count > 0)
                {
                    var p = q.Dequeue();
                    for (int d = 0; d < 4; d++)
                    {
                        int nr = p.R + dr[d], nc = p.C + dc[d];
                        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
                            grid[nr][nc] == '1' && !seen[nr, nc])
                        { seen[nr, nc] = true; q.Enqueue((nr, nc)); }
                    }
                }
            }
        return count;
    }
}
```

**Complexity:** `O(RC)` time and `O(RC)` space.
