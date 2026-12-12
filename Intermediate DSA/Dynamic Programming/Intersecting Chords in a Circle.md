# Intersecting Chords in a Circle

**Problem.** Count ways to draw `A` non-intersecting chords between `2A` points on a circle. The source gives no modulus; this implementation returns the exact count.

**Approach.** Pair the first point with each possible partner; the points on either side form independent subproblems (Catalan recurrence).

```csharp
using System;
using System.Numerics;

public class Solution
{
    public BigInteger NonIntersectingChordWays(int a)
    {
        if (a < 0) throw new ArgumentOutOfRangeException(nameof(a));
        var dp = new BigInteger[a + 1]; dp[0] = 1;
        for (int n = 1; n <= a; n++)
            for (int left = 0; left < n; left++) dp[n] += dp[left] * dp[n - 1 - left];
        return dp[a];
    }
}
```

**Complexity:** `O(A²)` time and `O(A)` space.
