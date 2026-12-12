# Custom Hash Map with Chaining

**Problem.** Implement an integer-to-integer hash map supporting `Put`, `Get`, and `Remove`. The source gives no API contract; missing keys return `-1`.

**Approach.** Hash keys into a fixed bucket array and resolve collisions with linked lists.

```csharp
using System;
using System.Collections.Generic;

public class MyHashMap
{
    private readonly List<(int Key, int Value)>[] buckets = new List<(int, int)>[1009];
    private int Bucket(int key) => (int)((uint)key % (uint)buckets.Length);
    public void Put(int key, int value)
    {
        int b = Bucket(key);
        if (buckets[b] == null) buckets[b] = new List<(int, int)>();
        for (int i = 0; i < buckets[b].Count; i++)
            if (buckets[b][i].Key == key) { buckets[b][i] = (key, value); return; }
        buckets[b].Add((key, value));
    }
    public int Get(int key)
    {
        var list = buckets[Bucket(key)];
        if (list != null) foreach (var pair in list) if (pair.Key == key) return pair.Value;
        return -1;
    }
    public void Remove(int key)
    {
        var list = buckets[Bucket(key)];
        if (list == null) return;
        for (int i = 0; i < list.Count; i++)
            if (list[i].Key == key) { list.RemoveAt(i); return; }
    }
}
```

**Complexity:** Expected `O(1)` per operation with a well-distributed hash; `O(n)` worst case.
