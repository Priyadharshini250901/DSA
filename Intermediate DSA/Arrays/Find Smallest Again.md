# Find Smallest Again

**Problem.** Given an integer array and a rank `B`, return the `B`th-smallest sum among all triplets of distinct indices.

**Approach.** Sort the array and binary-search the answer. For each candidate sum, count triplets at or below it using a fixed first index and two pointers.

```csharp
using System;

public class Solution
{
    public long FindSmallestAgain(int[] values, long rank)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        if (values.Length < 3) throw new ArgumentException("At least three values are required.");

        Array.Sort(values);
        long low = (long)values[0] + values[1] + values[2];
        long high = (long)values[^1] + values[^2] + values[^3];

        while (low < high)
        {
            long mid = low + (high - low) / 2;
            if (CountTripletsAtMost(values, mid) >= rank)
                high = mid;
            else
                low = mid + 1;
        }

        return low;
    }

    private long CountTripletsAtMost(int[] values, long target)
    {
        long count = 0;
        for (int first = 0; first < values.Length - 2; first++)
        {
            int left = first + 1, right = values.Length - 1;
            while (left < right)
            {
                long sum = (long)values[first] + values[left] + values[right];
                if (sum <= target)
                {
                    count += right - left;
                    left++;
                }
                else
                {
                    right--;
                }
            }
        }
        return count;
    }
}
```

**Complexity:** `O(n² log R)` time and `O(1)` extra space after sorting, where `R` is the answer range.
