# Number of Islands

## Problem

Given a rectangular grid of `'1'` land and `'0'` water, count islands connected horizontally or vertically.

## Approach

Visit each unvisited land cell and breadth-first search its connected component.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class NumberOfIslands {
    private static readonly int[] RowStep = { -1, 1, 0, 0 };
    private static readonly int[] ColumnStep = { 0, 0, -1, 1 };

    public int count(char[][] grid) {
        if (grid == null) throw new ArgumentException("Grid must not be null.");
        int rows = grid.Length;
        if (rows == 0) return 0;
        if (grid[0] == null) throw new ArgumentException("Grid must be rectangular.");
        int columns = grid[0].Length;
        foreach (char[] row in grid)
            if (row == null || row.Length != columns)
                throw new ArgumentException("Grid must be rectangular.");

        bool[,] visited = new bool[rows, columns];
        int islands = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < columns; c++) {
                if (grid[r][c] != '1' || visited[r, c]) continue;
                islands++;
                Queue<int> queue = new Queue<int>();
                queue.Enqueue(r * columns + c);
                visited[r, c] = true;
                while (queue.Count > 0) {
                    int cell = queue.Dequeue();
                    int row = cell / columns, column = cell % columns;
                    for (int direction = 0; direction < 4; direction++) {
                        int nextRow = row + RowStep[direction];
                        int nextColumn = column + ColumnStep[direction];
                        if (nextRow >= 0 && nextRow < rows &&
                            nextColumn >= 0 && nextColumn < columns &&
                            grid[nextRow][nextColumn] == '1' && !visited[nextRow, nextColumn]) {
                            visited[nextRow, nextColumn] = true;
                            queue.Enqueue(nextRow * columns + nextColumn);
                        }
                    }
                }
            }
        }
        return islands;
    }
}
```

## Complexity

- Time: `O(rows × columns)`.
- Extra space: `O(rows × columns)`.
