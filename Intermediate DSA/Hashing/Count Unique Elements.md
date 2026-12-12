# Count Unique Elements

**Problem.** Count values that occur exactly once in the array. This interprets the source title as counting singleton values (not merely distinct values).

**Approach.** Count frequencies, then count dictionary entries with frequency one.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int CountUnique(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var counts = new Dictionary<int, int>();
        foreach (int x in values) counts[x] = counts.TryGetValue(x, out int c) ? c + 1 : 1;
        int answer = 0;
        foreach (int count in counts.Values) if (count == 1) answer++;
        return answer;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
