# H-Index II

**Problem.** Given citations sorted in ascending order, return the largest `h` such that at least `h` papers have `h` or more citations.

**Approach.** Binary-search the first index where citations are at least the number of papers remaining.

```csharp
using System;

public class Solution
{
    public int HIndex(int[] citations)
    {
        if (citations == null) throw new ArgumentNullException(nameof(citations));
        int n = citations.Length, left = 0, right = n;
        while (left < right)
        {
            int mid = left + (right - left) / 2;
            if (citations[mid] >= n - mid) right = mid;
            else left = mid + 1;
        }
        return n - left;
    }
}
```

**Complexity:** `O(log n)` time and `O(1)` space.
