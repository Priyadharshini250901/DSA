# Print All Maze Paths

**Problem.** Return all paths from the top-left to the bottom-right of a rectangular grid, moving only right (`R`) or down (`D`). The source gives only the title; this standard unobstructed-maze contract is assumed.

**Approach.** Recursively append each legal move, then backtrack.

```csharp
using System;
using System.Collections.Generic;
using System.Text;

public class Solution
{
    public IList<string> MazePaths(int rows, int columns)
    {
        if (rows < 0 || columns < 0) throw new ArgumentOutOfRangeException();
        var result = new List<string>();
        if (rows == 0 || columns == 0) return result;
        Build(0, 0, rows, columns, new StringBuilder(), result);
        return result;
    }

    private void Build(int r, int c, int rows, int cols, StringBuilder path, IList<string> result)
    {
        if (r == rows - 1 && c == cols - 1) { result.Add(path.ToString()); return; }
        if (c + 1 < cols) { path.Append('R'); Build(r, c + 1, rows, cols, path, result); path.Length--; }
        if (r + 1 < rows) { path.Append('D'); Build(r + 1, c, rows, cols, path, result); path.Length--; }
    }
}
```

**Complexity:** `O(binomial(R+C-2,R-1) · (R+C))` time including output and `O(R+C)` call-stack space.
