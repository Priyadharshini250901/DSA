# Search in a Sorted Array of Unknown Size

**Problem.** Search for a target in an ascending array through an accessor that returns `int.MaxValue` for out-of-range indices. Return its index or `-1`. This accessor contract is assumed because the source gives only the title.

**Approach.** Double the upper bound until it reaches or passes the target, then binary-search that range.

```csharp
using System;

public class Solution
{
    public int Search(Func<int, int> get, int target)
    {
        if (get == null) throw new ArgumentNullException(nameof(get));
        int high = 1;
        while (get(high) < target && high < int.MaxValue / 2) high *= 2;
        int left = 0, right = high;
        while (left <= right)
        {
            int mid = left + (right - left) / 2, value = get(mid);
            if (value == target) return mid;
            if (value < target) left = mid + 1;
            else right = mid - 1;
        }
        return -1;
    }
}
```

**Complexity:** `O(log p)` accessor calls for target position `p`; `O(1)` extra space.
