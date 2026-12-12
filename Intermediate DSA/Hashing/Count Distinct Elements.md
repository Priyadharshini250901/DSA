# Count Distinct Elements

**Problem.** Return the number of distinct values in an integer array. The source gives no constraints.

**Approach.** Insert all values into a hash set; its size is the distinct count.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int CountDistinct(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        return new HashSet<int>(values).Count;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
