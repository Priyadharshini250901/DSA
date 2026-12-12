# Shortest Distance in a Maze / Shortest Path in Binary Maze with Hurdles

**Problem.** Given a binary maze, start cell, and destination cell, return the shortest four-directional path length through open cells, or `-1` if unreachable. This also covers the source's “Shortest Path in a Binary Maze with Hurdles”; the source gives no interface contract, so this standard form is assumed.

**Approach.** BFS computes the minimum distance in the unweighted grid.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int ShortestDistance(int[][] maze, int startRow, int startCol, int endRow, int endCol)
    {
        if (maze == null || maze.Length == 0) return -1;
        int rows = maze.Length, cols = maze[0].Length;
        if (!Open(startRow, startCol) || !Open(endRow, endCol)) return -1;
        var dist = new int[rows, cols]; for (int r = 0; r < rows; r++) for (int c = 0; c < cols; c++) dist[r, c] = -1;
        var q = new Queue<(int R, int C)>(); q.Enqueue((startRow, startCol)); dist[startRow, startCol] = 0;
        int[] dr = { 1, -1, 0, 0 }, dc = { 0, 0, 1, -1 };
        while (q.Count > 0)
        {
            var p = q.Dequeue(); if (p.R == endRow && p.C == endCol) return dist[p.R, p.C];
            for (int i = 0; i < 4; i++)
            {
                int r = p.R + dr[i], c = p.C + dc[i];
                if (Open(r, c) && dist[r, c] == -1)
                { dist[r, c] = dist[p.R, p.C] + 1; q.Enqueue((r, c)); }
            }
        }
        return -1;
        bool Open(int r, int c) => r >= 0 && r < rows && c >= 0 && c < cols && maze[r][c] == 1;
    }
}
```

**Complexity:** `O(RC)` time and `O(RC)` space.
