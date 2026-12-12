# Parking Ice Cream Truck (Maximum Element in Each Window)

## Problem
Given an integer array and a window size `k`, return the maximum value in each contiguous window of size `k`.

## Approach
Maintain a deque of indices with decreasing values. Remove expired indices from the front and dominated values from the back; the front is each window's maximum.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class SlidingWindowMaximum
{
    public static int[] Maxima(int[] values, int k)
    {
        if (values == null || k <= 0 || k > values.Length) return Array.Empty<int>();
        int[] result = new int[values.Length - k + 1];
        var deque = new LinkedList<int>();
        for (int i = 0; i < values.Length; i++)
        {
            while (deque.Count > 0 && deque.First.Value <= i - k) deque.RemoveFirst();
            while (deque.Count > 0 && values[deque.Last.Value] <= values[i]) deque.RemoveLast();
            deque.AddLast(i);
            if (i >= k - 1) result[i - k + 1] = values[deque.First.Value];
        }
        return result;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(k)`
