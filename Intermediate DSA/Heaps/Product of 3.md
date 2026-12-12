# Product of 3

**Problem.** For each array prefix of length at least three, return the maximum product of any three values in that prefix; return `-1` for shorter prefixes. This is the standard contract for the source title.

**Approach.** Track the three largest values and two smallest values; the maximum is either the top three product or the two minima times the maximum.

```csharp
using System;

public class Solution
{
    public long[] ProductOfThree(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var answer = new long[values.Length];
        long a = long.MinValue, b = long.MinValue, c = long.MinValue;
        long low1 = long.MaxValue, low2 = long.MaxValue;
        for (int i = 0; i < values.Length; i++)
        {
            long x = values[i];
            if (x >= a) { c = b; b = a; a = x; }
            else if (x >= b) { c = b; b = x; }
            else if (x > c) c = x;
            if (x <= low1) { low2 = low1; low1 = x; }
            else if (x < low2) low2 = x;
            answer[i] = i < 2 ? -1 : Math.Max(a * b * c, a * low1 * low2);
        }
        return answer;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` auxiliary space (excluding output).
