# K Places Apart

**Problem.** Sort an array in which every value is at most `k` positions from its sorted position. The source gives only the title; this standard nearly-sorted-array contract is assumed.

**Approach.** Keep a min-heap of at most `k+1` candidates and emit the smallest value as the window advances.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int[] SortKSorted(int[] values, int k)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var heap = new PriorityQueue<int, int>();
        var result = new int[values.Length]; int write = 0;
        foreach (int x in values)
        {
            heap.Enqueue(x, x);
            if (heap.Count > k + 1) result[write++] = heap.Dequeue();
        }
        while (heap.Count > 0) result[write++] = heap.Dequeue();
        return result;
    }
}
```

**Complexity:** `O(n log(k+1))` time and `O(k)` auxiliary space.
