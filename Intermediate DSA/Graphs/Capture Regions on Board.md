# Capture Regions on Board

**Problem.** On an `X`/`O` board, replace every `O` region not connected to the border with `X`; preserve border-connected `O` cells.

**Approach.** Flood-fill border-connected `O` cells as safe, then flip all remaining `O` cells.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public void Capture(char[][] board)
    {
        if (board == null || board.Length == 0) return;
        int rows = board.Length, cols = board[0].Length;
        var q = new Queue<(int R, int C)>();
        void Add(int r, int c)
        {
            if (r >= 0 && r < rows && c >= 0 && c < cols && board[r][c] == 'O')
            { board[r][c] = '#'; q.Enqueue((r, c)); }
        }
        for (int r = 0; r < rows; r++) { Add(r, 0); Add(r, cols - 1); }
        for (int c = 0; c < cols; c++) { Add(0, c); Add(rows - 1, c); }
        int[] dr = { 1, -1, 0, 0 }, dc = { 0, 0, 1, -1 };
        while (q.Count > 0)
        {
            var (r, c) = q.Dequeue();
            for (int d = 0; d < 4; d++) Add(r + dr[d], c + dc[d]);
        }
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++) board[r][c] = board[r][c] == '#' ? 'O' : 'X';
    }
}
```

**Complexity:** `O(RC)` time and `O(RC)` space.
