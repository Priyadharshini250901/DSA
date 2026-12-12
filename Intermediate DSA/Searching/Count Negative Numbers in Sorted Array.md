# Negative Numbers in Sorted Array

**Problem.** Given an ascending sorted integer array, return the number of negative values. The source gives only the title; this standard contract is assumed.

**Approach.** Binary-search the first non-negative element; its index equals the negative count.

```csharp
using System;

public class Solution
{
    public int CountNegatives(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        int left = 0, right = values.Length;
        while (left < right)
        {
            int mid = left + (right - left) / 2;
            if (values[mid] < 0) left = mid + 1;
            else right = mid;
        }
        return left;
    }
}
```

**Complexity:** `O(log n)` time and `O(1)` space.
