# Ath Largest Element

**Problem.** Return the `k`th largest element in an integer array. The source gives no constraints; `k` is 1-indexed and must be valid.

**Approach.** Maintain a min-heap of the largest `k` values seen.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int KthLargest(int[] values, int k)
    {
        if (values == null || k < 1 || k > values.Length) throw new ArgumentOutOfRangeException(nameof(k));
        var heap = new PriorityQueue<int, int>();
        foreach (int x in values)
        {
            heap.Enqueue(x, x);
            if (heap.Count > k) heap.Dequeue();
        }
        return heap.Peek();
    }
}
```

**Complexity:** `O(n log k)` time and `O(k)` space.
