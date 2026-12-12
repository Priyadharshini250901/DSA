# N Integers Containing Only 1, 2, and 3

## Problem
Given an array whose values are only `1`, `2`, or `3`, return the length of the shortest contiguous subarray containing all three values, or `0` if no such subarray exists. This standard interpretation is assumed because the source only names the question.

## Approach
Record the latest position of each value. Once all three have appeared, the shortest window ending at the current index begins at the earliest of those latest positions.

## C# solution
```csharp
using System;

public class ShortestWindow123
{
    public static int Length(int[] values)
    {
        int[] last = { -1, -1, -1 };
        int best = int.MaxValue;
        for (int i = 0; i < values.Length; i++)
        {
            if (values[i] < 1 || values[i] > 3) throw new ArgumentException("Values must be 1, 2, or 3.");
            last[values[i] - 1] = i;
            if (last[0] >= 0 && last[1] >= 0 && last[2] >= 0)
                best = Math.Min(best, i - Math.Min(last[0], Math.Min(last[1], last[2])) + 1);
        }
        return best == int.MaxValue ? 0 : best;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
