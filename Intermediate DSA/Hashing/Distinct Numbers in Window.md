# Distinct Numbers in Window

**Problem.** For every contiguous window of size `k`, return the number of distinct values in that window. The source gives no constraints.

**Approach.** Maintain a frequency map while adding the next value and removing the value leaving the window.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int[] DistinctInWindows(int[] values, int k)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        if (k <= 0 || k > values.Length) return Array.Empty<int>();
        var freq = new Dictionary<int, int>();
        var result = new int[values.Length - k + 1];
        for (int i = 0; i < values.Length; i++)
        {
            freq[values[i]] = freq.TryGetValue(values[i], out int c) ? c + 1 : 1;
            if (i >= k)
            {
                int old = values[i - k];
                if (--freq[old] == 0) freq.Remove(old);
            }
            if (i >= k - 1) result[i - k + 1] = freq.Count;
        }
        return result;
    }
}
```

**Complexity:** `O(n)` expected time and `O(k)` space.
