# Tower of Hanoi

**Problem.** Return the moves needed to transfer `n` disks from peg `1` to peg `3`, using peg `2` as auxiliary. The source gives no constraints; pegs are numbered `1`, `2`, and `3`.

**Approach.** Move `n-1` disks to the spare peg, move the largest disk, then move the smaller stack onto it.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public List<(int From, int To)> TowerOfHanoi(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        var moves = new List<(int, int)>();
        Move(n, 1, 3, 2, moves);
        return moves;
    }

    private void Move(int n, int from, int to, int spare, List<(int, int)> moves)
    {
        if (n == 0) return;
        Move(n - 1, from, spare, to, moves);
        moves.Add((from, to));
        Move(n - 1, spare, to, from, moves);
    }
}
```

**Complexity:** `O(2^n)` time and output space; `O(n)` call-stack space.
