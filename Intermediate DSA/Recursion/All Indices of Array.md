# All Indices of Array

**Problem.** Given an array and a target, return all indices at which the target occurs, in increasing order. The source gives no constraints.

**Approach.** Inspect one position per recursive call and append matching indices.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public List<int> AllIndices(int[] values, int target)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var result = new List<int>();
        Find(values, target, 0, result);
        return result;
    }

    private void Find(int[] a, int target, int i, List<int> result)
    {
        if (i == a.Length) return;
        if (a[i] == target) result.Add(i);
        Find(a, target, i + 1, result);
    }
}
```

**Complexity:** `O(n)` time, `O(k)` output space for `k` matches, and `O(n)` call-stack space.
