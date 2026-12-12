# Shortest Distance in a Maze

## Problem

Given a rectangular grid where `0` is blocked and `1` is open, return the shortest number of up/down/left/right moves from a start cell to a destination cell. Return `-1` if no path exists.

The source gives only the title; this assumes the standard four-direction grid path contract (not the rolling-ball variant).

## Approach

Breadth-first search visits cells in non-decreasing path length. Mark cells when enqueuing them so each is processed once.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class ShortestMazeDistance {
    private static readonly int[] RowStep = { -1, 1, 0, 0 };
    private static readonly int[] ColumnStep = { 0, 0, -1, 1 };

    public int shortestPath(int[][] maze, int startRow, int startColumn,
                            int destinationRow, int destinationColumn) {
        if (maze == null || maze.Length == 0 || maze[0] == null || maze[0].Length == 0)
            return -1;
        int rows = maze.Length, columns = maze[0].Length;
        foreach (int[] row in maze)
            if (row == null || row.Length != columns)
                throw new ArgumentException("Maze must be rectangular.");
        if (!inside(startRow, startColumn, rows, columns) ||
            !inside(destinationRow, destinationColumn, rows, columns) ||
            maze[startRow][startColumn] != 1 || maze[destinationRow][destinationColumn] != 1)
            return -1;

        int[,] distance = new int[rows, columns];
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < columns; c++) distance[r, c] = -1;
        Queue<int> queue = new Queue<int>();
        queue.Enqueue(startRow * columns + startColumn);
        distance[startRow, startColumn] = 0;
        while (queue.Count > 0) {
            int cell = queue.Dequeue();
            int row = cell / columns, column = cell % columns;
            if (row == destinationRow && column == destinationColumn)
                return distance[row, column];
            for (int direction = 0; direction < 4; direction++) {
                int nextRow = row + RowStep[direction];
                int nextColumn = column + ColumnStep[direction];
                if (inside(nextRow, nextColumn, rows, columns) &&
                    maze[nextRow][nextColumn] == 1 && distance[nextRow, nextColumn] == -1) {
                    distance[nextRow, nextColumn] = distance[row, column] + 1;
                    queue.Enqueue(nextRow * columns + nextColumn);
                }
            }
        }
        return -1;
    }

    private bool inside(int row, int column, int rows, int columns) {
        return row >= 0 && row < rows && column >= 0 && column < columns;
    }
}
```

## Complexity

- Time: `O(rows × columns)`.
- Extra space: `O(rows × columns)`.
