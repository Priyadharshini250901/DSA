# Search in Rotated Sorted Array

**Problem.** Search for `target` in a strictly increasing array rotated at an unknown pivot; return its index or `-1`. The source gives only the title; this standard distinct-value contract is assumed.

**Approach.** At each binary-search step, one half is sorted. Keep the half whose range can contain the target.

```csharp
using System;

public class Solution
{
    public int Search(int[] values, int target)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        int left = 0, right = values.Length - 1;
        while (left <= right)
        {
            int mid = left + (right - left) / 2;
            if (values[mid] == target) return mid;
            if (values[left] <= values[mid])
            {
                if (values[left] <= target && target < values[mid]) right = mid - 1;
                else left = mid + 1;
            }
            else
            {
                if (values[mid] < target && target <= values[right]) left = mid + 1;
                else right = mid - 1;
            }
        }
        return -1;
    }
}
```

**Complexity:** `O(log n)` time and `O(1)` space.
