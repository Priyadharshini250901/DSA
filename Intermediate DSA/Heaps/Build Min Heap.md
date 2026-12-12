# Build a Min Heap from Array Elements

**Problem.** Rearrange an integer array in place so it represents a min-heap.

**Approach.** Apply bottom-up sift-down from the last internal node to the root.

```csharp
using System;

public class Solution
{
    public void BuildMinHeap(int[] values)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        for (int i = values.Length / 2 - 1; i >= 0; i--) SiftDown(values, i);
    }
    private void SiftDown(int[] a, int i)
    {
        while (true)
        {
            int smallest = i, left = 2 * i + 1, right = left + 1;
            if (left < a.Length && a[left] < a[smallest]) smallest = left;
            if (right < a.Length && a[right] < a[smallest]) smallest = right;
            if (smallest == i) return;
            (a[i], a[smallest]) = (a[smallest], a[i]); i = smallest;
        }
    }
}
```

**Complexity:** `O(n)` time and `O(1)` extra space.
