# Valid Path

**Problem.** A rectangle has integer grid points from `(0,0)` through `(X,Y)`. Given circles of radius `R`, determine whether an eight-directional path from `(0,0)` to `(X,Y)` can avoid every point lying inside or on a circle. The source gives only the title; this common grid-circle contract is assumed.

**Approach.** Mark blocked lattice points by testing their squared distance from every circle, then use BFS with eight neighboring moves.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public bool IsValidPath(int xMax, int yMax, int radius, int[] centerX, int[] centerY)
    {
        if (centerX == null || centerY == null || centerX.Length != centerY.Length)
            throw new ArgumentException("Circle center arrays must match.");
        if (xMax < 0 || yMax < 0 || radius < 0) throw new ArgumentOutOfRangeException();
        var blocked = new bool[xMax + 1, yMax + 1];
        for (int x = 0; x <= xMax; x++)
            for (int y = 0; y <= yMax; y++)
                for (int i = 0; i < centerX.Length; i++)
                {
                    long dx = x - centerX[i], dy = y - centerY[i];
                    if (dx * dx + dy * dy <= (long)radius * radius) { blocked[x, y] = true; break; }
                }
        if (blocked[0, 0] || blocked[xMax, yMax]) return false;
        var seen = new bool[xMax + 1, yMax + 1]; var q = new Queue<(int X, int Y)>();
        q.Enqueue((0, 0)); seen[0, 0] = true;
        int[] sx = { -1, -1, -1, 0, 0, 1, 1, 1 }, sy = { -1, 0, 1, -1, 1, -1, 0, 1 };
        while (q.Count > 0)
        {
            var p = q.Dequeue(); if (p.X == xMax && p.Y == yMax) return true;
            for (int i = 0; i < 8; i++)
            {
                int nx = p.X + sx[i], ny = p.Y + sy[i];
                if (nx >= 0 && nx <= xMax && ny >= 0 && ny <= yMax && !blocked[nx, ny] && !seen[nx, ny])
                { seen[nx, ny] = true; q.Enqueue((nx, ny)); }
            }
        }
        return false;
    }
}
```

**Complexity:** `O((X+1)(Y+1)N)` preprocessing plus `O(XY)` BFS; `O(XY)` space.
