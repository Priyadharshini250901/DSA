# Minimum Difference

**Problem.** Choose one value from each row to form an array. Minimize the smallest absolute difference between any two values in the resulting array.

**Approach.** The closest pair must come from two different rows. Flatten and sort the values with their row identifiers; the closest cross-row pair appears among adjacent values in this sorted order.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long MinimumDifference(IList<int[]> rows)
    {
        if (rows == null || rows.Count < 2)
            throw new ArgumentException("At least two rows are required.", nameof(rows));

        var values = new List<(int Value, int Row)>();
        for (int row = 0; row < rows.Count; row++)
        {
            if (rows[row] == null || rows[row].Length == 0)
                throw new ArgumentException("Rows must not be empty.", nameof(rows));
            foreach (int value in rows[row])
                values.Add((value, row));
        }

        values.Sort((first, second) =>
        {
            int byValue = first.Value.CompareTo(second.Value);
            return byValue != 0 ? byValue : first.Row.CompareTo(second.Row);
        });

        long best = long.MaxValue;
        for (int i = 1; i < values.Count; i++)
        {
            if (values[i - 1].Row == values[i].Row) continue;
            best = Math.Min(best, (long)values[i].Value - values[i - 1].Value);
        }
        return best;
    }
}
```

**Complexity:** `O(N log N)` time and `O(N)` extra space, where `N` is the total number of values.
