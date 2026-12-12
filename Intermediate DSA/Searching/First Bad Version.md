# First Bad Version

**Problem.** Versions `1..n` are ordered so all versions after the first bad version are bad. Return the first bad version using a boolean predicate.

**Approach.** Binary-search the first version for which the predicate is true.

```csharp
using System;

public class Solution
{
    public int FirstBadVersion(int n, Func<int, bool> isBad)
    {
        if (isBad == null) throw new ArgumentNullException(nameof(isBad));
        int left = 1, right = n;
        while (left < right)
        {
            int mid = left + (right - left) / 2;
            if (isBad(mid)) right = mid;
            else left = mid + 1;
        }
        return n > 0 && isBad(left) ? left : -1;
    }
}
```

**Complexity:** `O(log n)` predicate calls and `O(1)` space.
