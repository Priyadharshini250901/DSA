# Add or Not

**Problem.** Given an array and a budget of increments, increase elements by a total of at most `B` so that as many elements as possible become equal. Return the maximum frequency and the target value.

**Approach.** Sort the values and use a sliding window. For each right endpoint, the minimum cost to raise every value in the window to the rightmost value is maintained incrementally.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public List<int> AddOrNot(int[] values, long budget)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        if (budget < 0) throw new ArgumentOutOfRangeException(nameof(budget));
        if (values.Length == 0) return new List<int> { 0, 0 };

        int[] sorted = (int[])values.Clone();
        Array.Sort(sorted);

        int left = 0, bestFrequency = 0, bestTarget = 0;
        long cost = 0;
        for (int right = 0; right < sorted.Length; right++)
        {
            if (right > 0)
                cost += ((long)sorted[right] - sorted[right - 1]) * (right - left);

            while (cost > budget)
            {
                cost -= (long)sorted[right] - sorted[left];
                left++;
            }

            int frequency = right - left + 1;
            if (frequency > bestFrequency)
            {
                bestFrequency = frequency;
                bestTarget = sorted[right];
            }
        }

        return new List<int> { bestFrequency, bestTarget };
    }
}
```

**Complexity:** `O(n log n)` time for sorting and `O(n)` extra space.
