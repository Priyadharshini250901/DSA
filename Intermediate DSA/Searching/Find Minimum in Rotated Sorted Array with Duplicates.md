# Find Minimum in Rotated Sorted Array II

**Problem.** Return the minimum value in a rotated non-decreasing array that may contain duplicates. This is the source's “Find Minimum in Rotated Sorted Array II” variant.

**Approach.** Compare the midpoint with the rightmost value; when equal, discard one right endpoint.

```csharp
using System;

public class Solution
{
    public int FindMin(int[] values)
    {
        if (values == null || values.Length == 0) throw new ArgumentException("Array must be non-empty.");
        int left = 0, right = values.Length - 1;
        while (left < right)
        {
            int mid = left + (right - left) / 2;
            if (values[mid] < values[right]) right = mid;
            else if (values[mid] > values[right]) left = mid + 1;
            else right--;
        }
        return values[left];
    }
}
```

**Complexity:** `O(log n)` average time, `O(n)` worst case with duplicates, and `O(1)` space.
