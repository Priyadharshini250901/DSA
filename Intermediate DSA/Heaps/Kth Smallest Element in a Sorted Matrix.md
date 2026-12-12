# Kth Smallest Element in a Sorted Matrix

**Problem.** Return the kth smallest value in a square matrix whose rows and columns are sorted ascending. The source gives no constraints; `k` is 1-indexed.

**Approach.** Seed a min-heap with the first value of each row and push the next value from a row when one is removed.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int KthSmallest(int[][] matrix, int k)
    {
        if (matrix == null || matrix.Length == 0) throw new ArgumentException("Matrix must be non-empty.");
        int n = matrix.Length;
        if (k < 1 || k > n * n) throw new ArgumentOutOfRangeException(nameof(k));
        var heap = new PriorityQueue<(int Value, int Row, int Col), int>();
        for (int r = 0; r < n; r++) heap.Enqueue((matrix[r][0], r, 0), matrix[r][0]);
        for (int i = 0; i < k; i++)
        {
            var item = heap.Dequeue();
            if (i == k - 1) return item.Value;
            int c = item.Col + 1;
            if (c < n) heap.Enqueue((matrix[item.Row][c], item.Row, c), matrix[item.Row][c]);
        }
        throw new InvalidOperationException();
    }
}
```

**Complexity:** `O(k log n)` time and `O(n)` space.
