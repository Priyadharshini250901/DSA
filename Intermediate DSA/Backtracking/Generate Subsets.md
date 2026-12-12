# Generate Subsets

**Problem.** Return every subset of an integer array, including the empty set. The source gives no duplicate contract; this solution treats input positions as distinct, so duplicate values may produce duplicate-valued subsets.

**Approach.** At each index, branch between excluding and including its value.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> Subsets(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var result = new List<IList<int>>();
        Build(values, 0, new List<int>(), result);
        return result;
    }

    private void Build(int[] a, int i, List<int> path, IList<IList<int>> result)
    {
        if (i == a.Length) { result.Add(new List<int>(path)); return; }
        Build(a, i + 1, path, result);
        path.Add(a[i]); Build(a, i + 1, path, result); path.RemoveAt(path.Count - 1);
    }
}
```

**Complexity:** `O(n · 2^n)` time including output and `O(n)` auxiliary space.
