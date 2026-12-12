# Target Sum

**Problem.** Assign `+` or `-` to every array value so the resulting sum equals `target`; return the number of assignments. The source gives no modulus; this implementation returns an exact `BigInteger`.

**Approach.** Dynamic programming maps each reachable signed sum to the number of ways to reach it.

```csharp
using System;
using System.Collections.Generic;
using System.Numerics;

public class Solution
{
    public BigInteger FindTargetSumWays(int[] values, int target)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var ways = new Dictionary<long, BigInteger> { [0] = BigInteger.One };
        foreach (int x in values)
        {
            var next = new Dictionary<long, BigInteger>();
            foreach (var pair in ways)
            {
                Add(next, pair.Key + x, pair.Value);
                Add(next, pair.Key - x, pair.Value);
            }
            ways = next;
        }
        return ways.TryGetValue(target, out var answer) ? answer : BigInteger.Zero;
    }
    private void Add(Dictionary<long, BigInteger> map, long sum, BigInteger count) =>
        map[sum] = map.TryGetValue(sum, out var old) ? old + count : count;
}
```

**Complexity:** `O(nS)` time and space in terms of `S`, the number of distinct reachable sums.
