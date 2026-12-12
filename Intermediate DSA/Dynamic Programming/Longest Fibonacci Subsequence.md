# Length of Longest Fibonacci Subsequence

**Problem.** Given a strictly increasing array of positive integers, return the length of its longest subsequence where every term after the first two is the sum of the previous two; return zero if none has length at least three.

**Approach.** For each pair of ending indices, look up whether their difference can be the preceding value and extend that pair's sequence.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int LenLongestFibSubseq(int[] a)
    {
        if (a == null) throw new ArgumentNullException(nameof(a));
        int n = a.Length, best = 0;
        var index = new Dictionary<int, int>();
        for (int i = 0; i < n; i++) index[a[i]] = i;
        var dp = new int[n, n];
        for (int j = 0; j < n; j++)
            for (int k = j + 1; k < n; k++)
            {
                int previous = a[k] - a[j];
                if (previous < a[j] && index.TryGetValue(previous, out int i) && i < j)
                {
                    dp[j, k] = Math.Max(3, dp[i, j] + 1);
                    best = Math.Max(best, dp[j, k]);
                }
            }
        return best;
    }
}
```

**Complexity:** `O(n²)` expected time and `O(n²)` space.
