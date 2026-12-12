# Knight on Chess Board

**Problem.** On an unobstructed board with `rows × columns` cells, return the minimum knight moves from `(startRow,startColumn)` to `(targetRow,targetColumn)`, using 1-based coordinates; return `-1` if unreachable.

**Approach.** Breadth-first search over the eight legal knight moves.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int KnightMoves(int rows, int columns, int startRow, int startColumn, int targetRow, int targetColumn)
    {
        int sr = startRow - 1, sc = startColumn - 1, tr = targetRow - 1, tc = targetColumn - 1;
        if (rows <= 0 || columns <= 0 || sr < 0 || sr >= rows || tr < 0 || tr >= rows ||
            sc < 0 || sc >= columns || tc < 0 || tc >= columns) return -1;
        var dist = new int[rows, columns]; for (int r = 0; r < rows; r++) for (int c = 0; c < columns; c++) dist[r, c] = -1;
        var q = new Queue<(int R, int C)>(); q.Enqueue((sr, sc)); dist[sr, sc] = 0;
        int[] dr = { 1, 1, -1, -1, 2, 2, -2, -2 }, dc = { 2, -2, 2, -2, 1, -1, 1, -1 };
        while (q.Count > 0)
        {
            var p = q.Dequeue(); if (p.R == tr && p.C == tc) return dist[p.R, p.C];
            for (int i = 0; i < 8; i++)
            {
                int r = p.R + dr[i], c = p.C + dc[i];
                if (r >= 0 && r < rows && c >= 0 && c < columns && dist[r, c] < 0)
                { dist[r, c] = dist[p.R, p.C] + 1; q.Enqueue((r, c)); }
            }
        }
        return -1;
    }
}
```

**Complexity:** `O(RC)` time and space.
