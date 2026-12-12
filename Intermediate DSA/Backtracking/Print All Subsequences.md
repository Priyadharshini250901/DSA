# Print All Subsequences

**Problem.** Return every subsequence of an integer array while preserving element order. The source gives no constraints; the empty subsequence is included.

**Approach.** Recurse with an include/exclude decision for each element.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> Subsequences(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var result = new List<IList<int>>();
        Build(values, 0, new List<int>(), result);
        return result;
    }

    private void Build(int[] a, int i, List<int> path, IList<IList<int>> result)
    {
        if (i == a.Length) { result.Add(new List<int>(path)); return; }
        path.Add(a[i]); Build(a, i + 1, path, result); path.RemoveAt(path.Count - 1);
        Build(a, i + 1, path, result);
    }
}
```

**Complexity:** `O(n · 2^n)` time including output and `O(n)` auxiliary space.
