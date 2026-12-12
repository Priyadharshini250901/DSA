# Heap Queries

**Problem.** Start with an empty min-heap and process queries: insert a value, or remove and report the minimum. An extract from an empty heap returns `-1`.

**Approach.** Use a min-priority queue. Query type `2` inserts its value; query type `1` extracts the minimum.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public List<int> ProcessQueries(int[][] queries)
    {
        if (queries == null) throw new ArgumentNullException(nameof(queries));

        var minHeap = new PriorityQueue<int, int>();
        var results = new List<int>();
        foreach (int[] query in queries)
        {
            if (query == null || query.Length != 2)
                throw new ArgumentException("Each query must contain a type and a value.", nameof(queries));

            if (query[0] == 2)
            {
                minHeap.Enqueue(query[1], query[1]);
            }
            else if (query[0] == 1)
            {
                results.Add(minHeap.Count == 0 ? -1 : minHeap.Dequeue());
            }
            else
            {
                throw new ArgumentException("Query type must be 1 (extract) or 2 (insert).", nameof(queries));
            }
        }

        return results;
    }
}
```

**Complexity:** `O(Q log Q)` time and `O(Q)` space.
