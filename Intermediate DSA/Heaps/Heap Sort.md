# Sort Array Using Heap

**Problem.** Sort an integer array in ascending order using heap sort.

**Approach.** Build a max-heap and repeatedly move its maximum to the end of the remaining prefix.

```csharp
using System;

public class Solution
{
    public void HeapSort(int[] a)
    {
        if (a == null) throw new ArgumentNullException(nameof(a));
        for (int i = a.Length / 2 - 1; i >= 0; i--) Sift(a, i, a.Length);
        for (int end = a.Length - 1; end > 0; end--)
        {
            (a[0], a[end]) = (a[end], a[0]);
            Sift(a, 0, end);
        }
    }
    private void Sift(int[] a, int i, int size)
    {
        while (true)
        {
            int largest = i, l = 2 * i + 1, r = l + 1;
            if (l < size && a[l] > a[largest]) largest = l;
            if (r < size && a[r] > a[largest]) largest = r;
            if (largest == i) return;
            (a[i], a[largest]) = (a[largest], a[i]); i = largest;
        }
    }
}
```

**Complexity:** `O(n log n)` time and `O(1)` extra space.
