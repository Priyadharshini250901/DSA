# Decreasing Increasing in One Function

**Problem.** Return the sequence `a, a-1, ..., 1, 1, ..., a-1, a`. The source gives no constraints; this standard interpretation returns an empty list when `a <= 0`.

**Approach.** Append while descending, recurse to one, then append while unwinding.

```csharp
using System.Collections.Generic;

public class Solution
{
    public List<int> DecreasingIncreasing(int a)
    {
        var result = new List<int>();
        Build(a, result);
        return result;
    }

    private void Build(int n, List<int> result)
    {
        if (n <= 0) return;
        result.Add(n);
        Build(n - 1, result);
        result.Add(n);
    }
}
```

**Complexity:** `O(a)` time and `O(a)` call-stack space.
