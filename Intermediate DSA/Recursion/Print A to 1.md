# Print A to 1

**Problem.** Return the integers from `a` down to `1`. The source provides no constraints; for `a <= 0`, return an empty list.

**Approach.** Append the current value before recursing to the next smaller value.

```csharp
using System.Collections.Generic;

public class Solution
{
    public List<int> PrintAToOne(int a)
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
    }
}
```

**Complexity:** `O(a)` time and `O(a)` call-stack space.
