# Frequency of Element Query

**Problem.** Given an array and query values, return the frequency of each query value. The source gives no constraints.

**Approach.** Build a frequency dictionary once and answer each query by lookup.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int[] Frequencies(int[] values, int[] queries)
    {
        if (values == null || queries == null) throw new ArgumentNullException();
        var counts = new Dictionary<int, int>();
        foreach (int x in values) counts[x] = counts.TryGetValue(x, out int c) ? c + 1 : 1;
        var answer = new int[queries.Length];
        for (int i = 0; i < queries.Length; i++)
            answer[i] = counts.TryGetValue(queries[i], out int c) ? c : 0;
        return answer;
    }
}
```

**Complexity:** `O(n+q)` expected time and `O(n)` space for `n` values and `q` queries.
