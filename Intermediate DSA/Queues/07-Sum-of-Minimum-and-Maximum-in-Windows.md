# Sum of Minimum and Maximum in Every Window

## Problem
Given an integer array and window size `k`, return the sum, over every contiguous window of size `k`, of that window's minimum plus maximum.

## Approach
Maintain one increasing deque for minimum indices and one decreasing deque for maximum indices. Add both front values for each complete window.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class SumOfWindowMinAndMax
{
    public static long Sum(int[] values, int k)
    {
        if (values == null || k <= 0 || k > values.Length) return 0;
        var minima = new LinkedList<int>();
        var maxima = new LinkedList<int>();
        long total = 0;
        for (int i = 0; i < values.Length; i++)
        {
            while (minima.Count > 0 && minima.First.Value <= i - k) minima.RemoveFirst();
            while (maxima.Count > 0 && maxima.First.Value <= i - k) maxima.RemoveFirst();
            while (minima.Count > 0 && values[minima.Last.Value] >= values[i]) minima.RemoveLast();
            while (maxima.Count > 0 && values[maxima.Last.Value] <= values[i]) maxima.RemoveLast();
            minima.AddLast(i);
            maxima.AddLast(i);
            if (i >= k - 1) total += (long)values[minima.First.Value] + values[maxima.First.Value];
        }
        return total;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(k)`
