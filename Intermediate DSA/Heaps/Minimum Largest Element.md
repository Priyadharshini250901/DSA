# Minimum Largest Element

**Problem.** An operation adds an element's original value to that element. After exactly `B` operations, minimize the largest array value.

**Approach.** Binary-search the smallest achievable maximum. For a candidate maximum `x`, each positive value `a` can absorb `(x - a) / a` operations without exceeding `x`. The candidate is feasible if the total capacity is at least `B`.

```csharp
using System;

public class Solution
{
    public long MinimumLargestElement(int[] values, long operationBudget)
    {
        if (values == null || values.Length == 0)
            throw new ArgumentException("At least one value is required.", nameof(values));
        if (operationBudget < 0)
            throw new ArgumentOutOfRangeException(nameof(operationBudget));

        int maximum = int.MinValue;
        foreach (int value in values) maximum = Math.Max(maximum, value);
        if (maximum <= 0) return maximum;

        long low = maximum;
        long high = (long)maximum * (operationBudget + 1);
        while (low < high)
        {
            long mid = low + (high - low) / 2;
            if (CanReach(values, operationBudget, mid))
                high = mid;
            else
                low = mid + 1;
        }
        return low;
    }

    private bool CanReach(int[] values, long budget, long maximum)
    {
        long capacity = 0;
        foreach (int value in values)
        {
            if (value <= 0) continue;
            capacity += (maximum - value) / value;
            if (capacity >= budget) return true;
        }
        return capacity >= budget;
    }
}
```

**Complexity:** `O(n log(max(A) · (B + 1)))` time and `O(1)` extra space.
