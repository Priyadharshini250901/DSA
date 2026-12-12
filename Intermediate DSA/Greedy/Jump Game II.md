# Jump Game II

**Problem.** Given non-negative maximum jump lengths, return the fewest jumps needed to reach the last index. If the end is unreachable, return `-1`. The source does not specify the unreachable result; this convention is assumed.

**Approach.** Greedily expand the current jump range and count a jump whenever the current range ends.

```csharp
using System;

public class Solution
{
    public int MinimumJumps(int[] jumps)
    {
        if (jumps == null) throw new ArgumentNullException(nameof(jumps));
        if (jumps.Length <= 1) return 0;
        int count = 0, end = 0, farthest = 0;
        for (int i = 0; i < jumps.Length - 1; i++)
        {
            farthest = (int)Math.Max(farthest, Math.Min((long)jumps.Length - 1, (long)i + jumps[i]));
            if (i == end)
            {
                if (farthest == end) return -1;
                count++; end = farthest;
                if (end >= jumps.Length - 1) return count;
            }
        }
        return -1;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` extra space.
