# Combination Sum II

**Problem.** Return unique combinations summing to `target` from an array that may contain duplicates; each input element can be used at most once. The source example is `[10,1,2,7,6,1,5]`, target `8`, yielding `[1,1,6]`, `[1,2,5]`, `[1,7]`, and `[2,6]`.

**Approach.** Sort candidates and skip equal values at the same recursion depth.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> CombinationSum2(int[] candidates, int target)
    {
        if (candidates == null) throw new ArgumentNullException(nameof(candidates));
        Array.Sort(candidates);
        var result = new List<IList<int>>();
        Build(candidates, 0, target, new List<int>(), result);
        return result;
    }

    private void Build(int[] a, int start, int remaining, List<int> path, IList<IList<int>> result)
    {
        if (remaining == 0) { result.Add(new List<int>(path)); return; }
        for (int i = start; i < a.Length && a[i] <= remaining; i++)
        {
            if (i > start && a[i] == a[i - 1]) continue;
            path.Add(a[i]); Build(a, i + 1, remaining - a[i], path, result); path.RemoveAt(path.Count - 1);
        }
    }
}
```

**Complexity:** `O(2^n)` time in the worst case and `O(n)` auxiliary space, excluding output.
