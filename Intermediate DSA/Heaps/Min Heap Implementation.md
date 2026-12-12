# Min Heap Implementation

**Problem.** Implement an integer min-heap with insertion, minimum lookup, and minimum extraction. The source gives no interface contract; an empty extraction/peek throws.

**Approach.** Store the complete tree in an array-backed list; sift inserted values up and extracted values down.

```csharp
using System;
using System.Collections.Generic;

public class MinHeap
{
    private readonly List<int> data = new List<int>();
    public int Count => data.Count;
    public void Insert(int value)
    {
        data.Add(value);
        int i = data.Count - 1;
        while (i > 0)
        {
            int p = (i - 1) / 2;
            if (data[p] <= data[i]) break;
            (data[p], data[i]) = (data[i], data[p]); i = p;
        }
    }
    public int Peek() => data.Count == 0 ? throw new InvalidOperationException() : data[0];
    public int ExtractMin()
    {
        if (data.Count == 0) throw new InvalidOperationException();
        int answer = data[0], last = data[data.Count - 1];
        data.RemoveAt(data.Count - 1);
        if (data.Count > 0)
        {
            data[0] = last; int i = 0;
            while (true)
            {
                int left = 2 * i + 1, right = left + 1, smallest = i;
                if (left < data.Count && data[left] < data[smallest]) smallest = left;
                if (right < data.Count && data[right] < data[smallest]) smallest = right;
                if (smallest == i) break;
                (data[i], data[smallest]) = (data[smallest], data[i]); i = smallest;
            }
        }
        return answer;
    }
}
```

**Complexity:** `O(log n)` per insertion/extraction and `O(1)` peek; `O(n)` storage.
