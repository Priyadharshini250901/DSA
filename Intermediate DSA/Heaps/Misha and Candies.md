# Misha and Candies

**Problem.** Given candy counts in boxes and a threshold `B`, repeatedly take the smallest box while its count is less than `B`, eat `floor(count/2)`, and put the remainder into the next-smallest box. Return the total eaten.

**Approach.** A min-priority queue keeps the next box choice efficient.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public long MishaAndCandies(int[] boxes, int threshold)
    {
        if (boxes == null) throw new ArgumentNullException(nameof(boxes));
        var heap = new PriorityQueue<int, int>();
        foreach (int x in boxes) heap.Enqueue(x, x);
        long eaten = 0;
        while (heap.Count > 0 && heap.Peek() < threshold)
        {
            int smallest = heap.Dequeue();
            eaten += smallest / 2;
            int remaining = smallest - smallest / 2;
            if (heap.Count > 0)
            {
                int combined = heap.Dequeue() + remaining;
                heap.Enqueue(combined, combined);
            }
        }
        return eaten;
    }
}
```

**Complexity:** `O(n log n)` time and `O(n)` space.
