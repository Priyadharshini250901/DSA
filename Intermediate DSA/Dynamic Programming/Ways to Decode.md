# Ways to Decode

**Problem.** Given a digit string encoded with `1 -> A` through `26 -> Z`, count valid decodings. A leading zero or an invalid zero-containing pair cannot be decoded. The source gives no modulus; this returns an exact `BigInteger`.

**Approach.** At each position, count valid one-digit and two-digit decodings using the previous two DP states.

```csharp
using System;
using System.Numerics;

public class Solution
{
    public BigInteger NumDecodings(string s)
    {
        if (s == null) throw new ArgumentNullException(nameof(s));
        if (s.Length == 0 || s[0] == '0') return BigInteger.Zero;
        BigInteger twoBack = 1, oneBack = 1;
        for (int i = 1; i < s.Length; i++)
        {
            BigInteger current = s[i] == '0' ? BigInteger.Zero : oneBack;
            int pair = (s[i - 1] - '0') * 10 + (s[i] - '0');
            if (pair >= 10 && pair <= 26) current += twoBack;
            twoBack = oneBack; oneBack = current;
        }
        return oneBack;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` auxiliary space.
