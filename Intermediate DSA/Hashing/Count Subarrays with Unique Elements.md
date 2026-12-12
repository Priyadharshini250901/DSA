# Count Subarrays with Unique Elements

**Problem.** Count the contiguous subarrays in which every value appears exactly once. Return the count modulo `1,000,000,007`.

**Approach.** Maintain a sliding window with no duplicate values. For each right endpoint, every suffix of the current window is a valid subarray ending there.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int CountSubarraysWithUniqueElements(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));

        const long Mod = 1_000_000_007;
        var frequency = new Dictionary<int, int>();
        int left = 0;
        long count = 0;

        for (int right = 0; right < values.Length; right++)
        {
            frequency.TryGetValue(values[right], out int current);
            frequency[values[right]] = current + 1;

            while (frequency[values[right]] > 1)
            {
                frequency[values[left]]--;
                left++;
            }

            count = (count + right - left + 1) % Mod;
        }

        return (int)count;
    }
}
```

**Complexity:** `O(n)` expected time and `O(n)` space.
