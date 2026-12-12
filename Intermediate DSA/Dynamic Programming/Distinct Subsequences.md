# Distinct Subsequences

**Problem.** Count how many subsequences of string `s` equal string `t`; subsequences preserve order but need not be contiguous. The source gives no modulus; this solution returns exact `BigInteger` counts.

**Approach.** Process characters of `s` and update matching prefixes of `t` from right to left.

```csharp
using System;
using System.Numerics;

public class Solution
{
    public BigInteger NumDistinct(string s, string t)
    {
        if (s == null || t == null) throw new ArgumentNullException();
        var dp = new BigInteger[t.Length + 1]; dp[0] = BigInteger.One;
        foreach (char c in s)
            for (int j = t.Length - 1; j >= 0; j--)
                if (c == t[j]) dp[j + 1] += dp[j];
        return dp[t.Length];
    }
}
```

**Complexity:** `O(|s||t|)` time and `O(|t|)` space.
