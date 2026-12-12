# LRU Cache

## Problem
Design a least-recently-used cache with fixed positive capacity. `Get(key)` returns the cached value or `-1`; `Put(key, value)` inserts or updates a value, evicting the least recently used entry when full.

## Approach
Use a dictionary for key lookup and a doubly linked list ordered from most recently used to least recently used. Move accessed entries to the front.

## C# solution
```csharp
using System.Collections.Generic;

public class LruCache
{
    private readonly int capacity;
    private readonly Dictionary<int, LinkedListNode<(int Key, int Value)>> entries =
        new Dictionary<int, LinkedListNode<(int, int)>>();
    private readonly LinkedList<(int Key, int Value)> recency =
        new LinkedList<(int, int)>();

    public LruCache(int capacity) { this.capacity = capacity; }

    public int Get(int key)
    {
        if (!entries.TryGetValue(key, out var node)) return -1;
        recency.Remove(node);
        recency.AddFirst(node);
        return node.Value.Value;
    }

    public void Put(int key, int value)
    {
        if (capacity <= 0) return;
        if (entries.TryGetValue(key, out var existing))
        {
            existing.Value = (key, value);
            recency.Remove(existing);
            recency.AddFirst(existing);
            return;
        }
        if (entries.Count == capacity)
        {
            var leastRecent = recency.Last;
            entries.Remove(leastRecent.Value.Key);
            recency.RemoveLast();
        }
        var added = recency.AddFirst((key, value));
        entries[key] = added;
    }
}
```

## Complexity
- Get and put: `O(1)` expected
- Extra space: `O(capacity)`
