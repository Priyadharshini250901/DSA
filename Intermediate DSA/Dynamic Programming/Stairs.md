# Stairs

**Problem.** Count ways to climb `n` stairs when each move is one or two steps. The source gives no constraints; this standard contract is assumed and returns an exact `BigInteger`.

**Approach.** The ways to reach step `i` are the sum of ways to reach `i-1` and `i-2`.

```csharp
using System;
using System.Numerics;

public class Solution
{
    public BigInteger ClimbStairs(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        BigInteger twoBack = 1, oneBack = 1;
        for (int i = 1; i < n; i++) (twoBack, oneBack) = (oneBack, twoBack + oneBack);
        return oneBack;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` auxiliary space.
