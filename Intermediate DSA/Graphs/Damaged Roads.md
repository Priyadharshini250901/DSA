# Damaged Roads

**Problem.** A rectangular grid has horizontal and vertical road segments with repair costs. Reconnect the grid with minimum cost. The source gives only the title; this assumes every segment in the resulting spanning connection can be selected once and that crossing a segment adds its cost per newly connected row/column.

**Approach.** Sort segment costs descending and greedily select the most expensive remaining segment first; multiply its cost by the number of opposite-direction components it joins.

```csharp
using System;
using System.Linq;

public class Solution
{
    public long MinimumRepairCost(int[] horizontal, int[] vertical)
    {
        if (horizontal == null || vertical == null) throw new ArgumentNullException();
        long cost = 0; int hPieces = 1, vPieces = 1;
        var edges = horizontal.Select(x => (Cost: (long)x, Horizontal: true))
            .Concat(vertical.Select(x => (Cost: (long)x, Horizontal: false)))
            .OrderByDescending(x => x.Cost);
        foreach (var edge in edges)
        {
            if (edge.Horizontal) { cost += edge.Cost * vPieces; hPieces++; }
            else { cost += edge.Cost * hPieces; vPieces++; }
        }
        return cost;
    }
}
```

**Complexity:** `O((H+V) log(H+V))` time and `O(H+V)` space.
