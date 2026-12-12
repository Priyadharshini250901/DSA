# Longest Consecutive Sequence

**Problem.** Return the length of the longest run of consecutive integer values in an unsorted array.

**Approach.** Start counting only at values whose predecessor is absent from the set.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int LongestConsecutive(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var set = new HashSet<int>(values);
        int best = 0;
        foreach (int x in set)
        {
            if (x != int.MinValue && set.Contains(x - 1)) continue;
            int current = x, length = 1;
            while (current != int.MaxValue && set.Contains(current + 1)) { current++; length++; }
            best = Math.Max(best, length);
        }
        return best;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
