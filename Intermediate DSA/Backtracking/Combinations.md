# Combinations

**Problem.** Return all size-`k` subsets of the integers `1` through `n`. The source gives only the title; this standard `n choose k` contract is assumed.

**Approach.** Build an increasing sequence, pruning choices that leave too few values to complete it.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> Combine(int n, int k)
    {
        if (n < 0 || k < 0) throw new ArgumentOutOfRangeException();
        var result = new List<IList<int>>();
        Build(1, n, k, new List<int>(), result);
        return result;
    }

    private void Build(int start, int n, int k, List<int> path, IList<IList<int>> result)
    {
        if (path.Count == k) { result.Add(new List<int>(path)); return; }
        for (int x = start; x <= n - (k - path.Count) + 1; x++)
        {
            path.Add(x); Build(x + 1, n, k, path, result); path.RemoveAt(path.Count - 1);
        }
    }
}
```

**Complexity:** `O(k · C(n,k))` time including output and `O(k)` auxiliary space.
