# Maximum Array Sum after B Negations

**Problem.** Negate exactly `B` array elements (an element may be chosen repeatedly) to maximize the final sum.

**Approach.** Negate the current smallest value each time using a min-heap; after all operations, sum the heap.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long MaximumSumAfterNegations(int[] values, int b)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        if (b < 0) throw new ArgumentOutOfRangeException(nameof(b));
        var heap = new PriorityQueue<int, int>();
        foreach (int x in values) heap.Enqueue(x, x);
        for (int i = 0; i < b && heap.Count > 0; i++)
        {
            int x = heap.Dequeue();
            heap.Enqueue(-x, -x);
        }
        long sum = 0;
        while (heap.Count > 0) sum += heap.Dequeue();
        return sum;
    }
}
```

**Complexity:** `O(n + B log n)` time and `O(n)` space.
