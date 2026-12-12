# Let's Party

**Problem.** Count ways for `n` people to attend a party either alone or paired with one other person. The source gives no modulus; this implementation returns exact `BigInteger` counts.

**Approach.** The first person can go alone, or pair with any of the other `n-1` people.

```csharp
using System;
using System.Numerics;

public class Solution
{
    public BigInteger PartyWays(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        BigInteger prev2 = 1, prev1 = 1;
        for (int i = 2; i <= n; i++)
        {
            BigInteger current = prev1 + (i - 1) * prev2;
            prev2 = prev1; prev1 = current;
        }
        return prev1;
    }
}
```

**Complexity:** `O(n)` arithmetic operations and `O(1)` auxiliary space.
