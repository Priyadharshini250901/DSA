# Contains Duplicate II

**Problem.** Determine whether equal values occur at indices whose distance is at most `k`.

**Approach.** Keep the most recent index for each value and compare it with the current index.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public bool ContainsNearbyDuplicate(int[] values, int k)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var last = new Dictionary<int, int>();
        for (int i = 0; i < values.Length; i++)
        {
            if (last.TryGetValue(values[i], out int previous) && i - previous <= k) return true;
            last[values[i]] = i;
        }
        return false;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
