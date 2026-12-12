# Print 1 to A

**Problem.** Return the integers from `1` through `a` in increasing order. The source provides no constraints; for `a <= 0`, return an empty list.

**Approach.** Recurse to `a - 1`, then append `a`.

```csharp
using System.Collections.Generic;

public class Solution
{
    public List<int> PrintOneToA(int a)
    {
        var result = new List<int>();
        Build(a, result);
        return result;
    }

    private void Build(int n, List<int> result)
    {
        if (n <= 0) return;
        Build(n - 1, result);
        result.Add(n);
    }
}
```

**Complexity:** `O(a)` time and `O(a)` call-stack space.
