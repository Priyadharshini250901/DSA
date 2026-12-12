# Seats

**Problem.** Given a string where `x` marks occupied seats, find the minimum adjacent moves needed to make all occupied seats consecutive. The source gives no constraints; return the move count, not the arrangement.

**Approach.** Gather occupied positions and move them toward their median after removing their original index gaps.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    private const int Mod = 10000003;
    public int MinimumMoves(string seats)
    {
        if (seats == null) throw new ArgumentNullException(nameof(seats));
        var positions = new List<long>();
        for (int i = 0; i < seats.Length; i++) if (seats[i] == 'x') positions.Add(i);
        if (positions.Count < 2) return 0;
        for (int i = 0; i < positions.Count; i++) positions[i] -= i;
        long median = positions[positions.Count / 2], moves = 0;
        foreach (long p in positions) moves = (moves + Math.Abs(p - median)) % Mod;
        return (int)moves;
    }
}
```

**Complexity:** `O(n)` time and `O(m)` space for `m` occupied seats.
