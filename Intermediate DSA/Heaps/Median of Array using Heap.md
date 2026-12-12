# Median of Array Using Heap

**Problem.** Return the median of a non-empty integer array. The source gives no even-length convention; this implementation returns the average of the two middle values.

**Approach.** Sort the values with a min-heap and read the middle one or two values.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public double Median(int[] values)
    {
        if (values == null || values.Length == 0) throw new ArgumentException("Array must be non-empty.");
        var heap = new PriorityQueue<int, int>();
        foreach (int x in values) heap.Enqueue(x, x);
        int middle = values.Length / 2, previous = 0, current = 0;
        for (int i = 0; i <= middle; i++) { previous = current; current = heap.Dequeue(); }
        return values.Length % 2 == 1 ? current : ((long)previous + current) / 2.0;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space.
