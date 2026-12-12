# K-th Symbol in Grammar

**Problem.** In row `n` of the grammar sequence (`0` expands to `01`, `1` to `10`), return the 1-indexed symbol at position `k`. The source includes “K-th Symbol in Grammar” and “Kth Symbol – Hard”; these are treated as the same standard problem.

**Approach.** Each row's first half is the previous row and the second half is its bitwise complement.

```csharp
using System;

public class Solution
{
    public int KthGrammar(int n, int k)
    {
        if (n < 1 || n > 31 || k < 1 || (long)k > (1L << (n - 1)))
            throw new ArgumentOutOfRangeException();
        if (n == 1) return 0;
        int half = 1 << (n - 2);
        return k <= half ? KthGrammar(n - 1, k) : 1 - KthGrammar(n - 1, k - half);
    }
}
```

**Complexity:** `O(n)` time and call-stack space.
