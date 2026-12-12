# Contains Duplicate

**Problem.** Determine whether an integer array contains any repeated value.

**Approach.** Insert each value into a set and stop when an insertion would repeat one.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public bool ContainsDuplicate(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var seen = new HashSet<int>();
        foreach (int x in values) if (!seen.Add(x)) return true;
        return false;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
