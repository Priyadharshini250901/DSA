# Print Array Using Recursion

**Problem.** Return all elements of an array in their original order, using recursion. The source gives no constraints; returning a list makes the output explicit.

**Approach.** Append each element and recurse to the next index.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public List<int> PrintArray(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var result = new List<int>();
        Copy(values, 0, result);
        return result;
    }

    private void Copy(int[] a, int i, List<int> result)
    {
        if (i == a.Length) return;
        result.Add(a[i]);
        Copy(a, i + 1, result);
    }
}
```

**Complexity:** `O(n)` time and output space, plus `O(n)` call-stack space.
