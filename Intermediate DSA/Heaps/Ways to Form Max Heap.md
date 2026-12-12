# Ways to Form Max Heap

**Problem.** Count the arrangements of `n` distinct keys that can form a max-heap. The source gives no modulus; this implementation returns the exact count as a `BigInteger`.

**Approach.** The root is fixed as the maximum. Count left-subtree sizes from the complete-tree shape, then combine ways using a binomial coefficient.

```csharp
using System;
using System.Numerics;

public class Solution
{
    public BigInteger CountMaxHeaps(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        var ways = new BigInteger[n + 1]; ways[0] = BigInteger.One;
        if (n >= 1) ways[1] = BigInteger.One;
        for (int size = 2; size <= n; size++)
        {
            int h = 0; while ((1 << (h + 1)) <= size) h++;
            int nodesAboveLast = (1 << h) - 1;
            int last = size - nodesAboveLast - 1;
            int left = ((1 << (h - 1)) - 1) + Math.Min(last, 1 << (h - 1));
            int right = size - 1 - left;
            ways[size] = Choose(size - 1, left) * ways[left] * ways[right];
        }
        return ways[n];
    }
    private BigInteger Choose(int n, int k)
    {
        BigInteger value = BigInteger.One;
        for (int i = 1; i <= k; i++) value = value * (n - k + i) / i;
        return value;
    }
}
```

**Complexity:** `O(n²)` time due to binomial calculations and `O(n)` space.
