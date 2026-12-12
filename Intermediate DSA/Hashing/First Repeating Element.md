# First Repeating Element

**Problem.** Return the first value in array order that occurs more than once, or `-1` if there is none. This is the standard interpretation of the title.

**Approach.** Count frequencies, then scan the original array and return the first repeated value.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int FirstRepeating(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var freq = new Dictionary<int, int>();
        foreach (int x in values) freq[x] = freq.TryGetValue(x, out int c) ? c + 1 : 1;
        foreach (int x in values) if (freq[x] > 1) return x;
        return -1;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
