# Sort Array in Given Order

**Problem.** Reorder `arr1` so its values that occur in `arr2` follow the order of `arr2`; append all remaining values in ascending order. The source gives only the title; this standard custom-order contract is assumed, and `arr2` is assumed to contain distinct values.

**Approach.** Count `arr1` frequencies, emit ordered values, then sort and emit the remaining values.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int[] RelativeSortArray(int[] arr1, int[] arr2)
    {
        if (arr1 == null || arr2 == null) throw new ArgumentNullException();
        var counts = new Dictionary<int, int>();
        foreach (int x in arr1) counts[x] = counts.TryGetValue(x, out int c) ? c + 1 : 1;
        var result = new List<int>(arr1.Length);
        foreach (int x in arr2)
            if (counts.TryGetValue(x, out int c))
            {
                for (int i = 0; i < c; i++) result.Add(x);
                counts.Remove(x);
            }
        var rest = new List<int>();
        foreach (var pair in counts) for (int i = 0; i < pair.Value; i++) rest.Add(pair.Key);
        rest.Sort(); result.AddRange(rest);
        return result.ToArray();
    }
}
```

**Complexity:** `O(n log n + m)` time and `O(n)` space.
