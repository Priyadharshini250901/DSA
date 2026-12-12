# Black Shapes

**Problem.** Count connected components of black (`X`) cells in a character grid. The source gives only the title; connectivity is assumed to be four-directional.

**Approach.** Scan the grid and start a flood fill whenever an unvisited `X` is found.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int CountBlackShapes(char[][] grid)
    {
        if (grid == null || grid.Length == 0) return 0;
        int rows = grid.Length, cols = grid[0].Length, count = 0;
        var seen = new bool[rows, cols];
        int[] dr = { 1, -1, 0, 0 }, dc = { 0, 0, 1, -1 };
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
            {
                if (grid[r][c] != 'X' || seen[r, c]) continue;
                count++; var q = new Queue<(int R, int C)>(); q.Enqueue((r, c)); seen[r, c] = true;
                while (q.Count > 0)
                {
                    var p = q.Dequeue();
                    for (int d = 0; d < 4; d++)
                    {
                        int nr = p.R + dr[d], nc = p.C + dc[d];
                        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
                            grid[nr][nc] == 'X' && !seen[nr, nc])
                        { seen[nr, nc] = true; q.Enqueue((nr, nc)); }
                    }
                }
            }
        return count;
    }
}
```

**Complexity:** `O(RC)` time and `O(RC)` space.
