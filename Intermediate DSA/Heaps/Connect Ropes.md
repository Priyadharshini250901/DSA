# Connect Ropes

**Problem.** Given rope lengths, repeatedly connect two ropes at a cost equal to their combined length; return the minimum total cost to connect them all.

**Approach.** Always connect the two shortest ropes first using a min-heap.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long MinimumConnectionCost(int[] lengths)
    {
        if (lengths == null) throw new ArgumentNullException(nameof(lengths));
        var heap = new PriorityQueue<long, long>();
        foreach (int x in lengths) heap.Enqueue(x, x);
        long cost = 0;
        while (heap.Count > 1)
        {
            long joined = heap.Dequeue() + heap.Dequeue();
            cost += joined; heap.Enqueue(joined, joined);
        }
        return cost;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space.
