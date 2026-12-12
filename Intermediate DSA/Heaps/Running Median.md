# Running Median

**Problem.** After each integer arrives in a stream, return the median of all values seen so far. For an even count, use the average of the two middle values.

**Approach.** Keep a max-heap for the lower half and a min-heap for the upper half, rebalancing so the lower half has at most one extra value.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public double[] RunningMedian(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var lower = new PriorityQueue<int, int>();
        var upper = new PriorityQueue<int, int>();
        var result = new double[values.Length];
        for (int i = 0; i < values.Length; i++)
        {
            int x = values[i];
            if (lower.Count == 0 || x <= lower.Peek()) lower.Enqueue(x, -x);
            else upper.Enqueue(x, x);
            if (lower.Count > upper.Count + 1) { int v = lower.Dequeue(); upper.Enqueue(v, v); }
            else if (upper.Count > lower.Count) { int v = upper.Dequeue(); lower.Enqueue(v, -v); }
            result[i] = lower.Count == upper.Count
                ? ((long)lower.Peek() + upper.Peek()) / 2.0
                : lower.Peek();
        }
        return result;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space.
