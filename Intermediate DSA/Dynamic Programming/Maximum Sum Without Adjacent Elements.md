# Maximum Sum Without Adjacent Elements

**Problem.** Return the maximum sum of a subset of a linear array with no two selected elements adjacent. The source gives no constraints; selecting no elements is allowed, so all-negative input returns zero.

**Approach.** For each value, choose between skipping it and adding it to the best sum two positions back.

```csharp
using System;

public class Solution
{
    public long MaxSumNonAdjacent(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        long twoBack = 0, oneBack = 0;
        foreach (int x in values)
        {
            long current = Math.Max(oneBack, twoBack + x);
            twoBack = oneBack; oneBack = current;
        }
        return oneBack;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` space.
