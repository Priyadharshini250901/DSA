# Largest Rectangle in Histogram

## Problem
Given non-negative bar heights of equal width, find the largest rectangular area that fits entirely beneath the histogram.

## Approach
Use an increasing stack of indices. When a lower bar arrives, each popped bar's maximal rectangle ends at the current index; a zero-height sentinel flushes the stack.

## C# solution
```csharp
using System.Collections.Generic;

public class LargestRectangleInHistogram
{
    public static long LargestArea(int[] heights)
    {
        long best = 0;
        var stack = new Stack<int>();
        for (int i = 0; i <= heights.Length; i++)
        {
            int current = i == heights.Length ? 0 : heights[i];
            while (stack.Count > 0 && heights[stack.Peek()] > current)
            {
                int height = heights[stack.Pop()];
                int left = stack.Count == 0 ? -1 : stack.Peek();
                best = System.Math.Max(best, (long)height * (i - left - 1));
            }
            if (i < heights.Length) stack.Push(i);
        }
        return best;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
