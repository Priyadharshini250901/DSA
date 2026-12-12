# Permutations

**Problem.** Return every ordering of the input array. The source gives no duplicate-handling contract; this implementation assumes values are distinct.

**Approach.** Choose each unused value for the next position and undo the choice after exploring it.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> Permute(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var result = new List<IList<int>>();
        Build(values, new bool[values.Length], new List<int>(), result);
        return result;
    }

    private void Build(int[] a, bool[] used, List<int> path, IList<IList<int>> result)
    {
        if (path.Count == a.Length) { result.Add(new List<int>(path)); return; }
        for (int i = 0; i < a.Length; i++)
        {
            if (used[i]) continue;
            used[i] = true; path.Add(a[i]);
            Build(a, used, path, result);
            path.RemoveAt(path.Count - 1); used[i] = false;
        }
    }
}
```

**Complexity:** `O(n · n!)` time including output and `O(n)` auxiliary space, excluding output.
