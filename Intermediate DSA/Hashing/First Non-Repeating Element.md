# First Non-Repeating Element

**Problem.** Return the first array value that occurs exactly once, or `-1` if none exists. The source gives no sentinel convention; `-1` is assumed.

**Approach.** Count values, then scan the original order for the first frequency of one.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int FirstNonRepeating(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var freq = new Dictionary<int, int>();
        foreach (int x in values) freq[x] = freq.TryGetValue(x, out int c) ? c + 1 : 1;
        foreach (int x in values) if (freq[x] == 1) return x;
        return -1;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
