# Time Based Key-Value Store

**Problem.** Support storing a value for a key at a timestamp and retrieving the value with the greatest timestamp not exceeding a query time. As in the standard contract, timestamps are inserted in strictly increasing order per key.

**Approach.** Store each key's timestamp-ordered entries and binary-search for the final eligible entry.

```csharp
using System;
using System.Collections.Generic;

public class TimeMap
{
    private readonly Dictionary<string, List<(int Time, string Value)>> data =
        new Dictionary<string, List<(int, string)>>();

    public void Set(string key, string value, int timestamp)
    {
        if (!data.TryGetValue(key, out var list)) data[key] = list = new List<(int, string)>();
        list.Add((timestamp, value));
    }

    public string Get(string key, int timestamp)
    {
        if (!data.TryGetValue(key, out var list)) return "";
        int left = 0, right = list.Count;
        while (left < right)
        {
            int mid = left + (right - left) / 2;
            if (list[mid].Time <= timestamp) left = mid + 1;
            else right = mid;
        }
        return left == 0 ? "" : list[left - 1].Value;
    }
}
```

**Complexity:** `O(1)` amortized `Set` and `O(log n)` `Get` for `n` values stored under that key.
