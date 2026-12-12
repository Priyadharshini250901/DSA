# Combination Sum

**Problem.** Return unique combinations of positive candidate values summing to `target`; each candidate may be reused any number of times. Candidates are treated as a set of values. The source includes `[2,3,6,7]`, target `7`, with combinations `[2,2,3]` and `[7]`.

**Approach.** Sort candidates, recurse from the current index to allow reuse, and stop once the remaining target is smaller than the next candidate.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public IList<IList<int>> CombinationSum(int[] candidates, int target)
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
            if (a[i] <= 0) throw new ArgumentException("Candidates must be positive.");
            if (i > start && a[i] == a[i - 1]) continue;
            path.Add(a[i]); Build(a, i, remaining - a[i], path, result); path.RemoveAt(path.Count - 1);
        }
    }
}
```

**Complexity:** Output-sensitive exponential time; `O(target/minCandidate)` call-stack space.
