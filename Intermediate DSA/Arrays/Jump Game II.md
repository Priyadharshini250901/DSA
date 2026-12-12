# Jump Game II

## Problem

Given non-negative maximum jump lengths, return the minimum number of jumps needed to reach the last index. Return `-1` if it is unreachable.

## Approach

Greedily scan each current jump range and track the farthest index reachable from it. Expand the range when its endpoint is reached.

## C# solution

```csharp
using System;

class JumpGameII {
    public int minimumJumps(int[] jumps) {
        if (jumps.Length <= 1) return 0;
        int jumpCount = 0, rangeEnd = 0, farthest = 0;
        for (int i = 0; i < jumps.Length - 1; i++) {
            if (jumps[i] < 0) throw new ArgumentException("Jump lengths must be non-negative.");
            farthest = Math.Max(farthest, (int)Math.Min(jumps.Length - 1L, (long)i + jumps[i]));
            if (i == rangeEnd) {
                if (farthest == rangeEnd) return -1;
                jumpCount++;
                rangeEnd = farthest;
                if (rangeEnd >= jumps.Length - 1) return jumpCount;
            }
        }
        return -1;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
