# Snapshot Array

**Problem.** Implement an array supporting `Set(index,value)`, `Snap()` to take a snapshot, and `Get(index,snapshotId)` to retrieve the value at that snapshot.

**Approach.** For each index, store only the values changed at each snapshot ID; binary-search the latest change not after the requested snapshot.

```csharp
using System;
using System.Collections.Generic;

public class SnapshotArray
{
    private readonly List<(int Id, int Value)>[] changes;
    private int snapId;
    public SnapshotArray(int length)
    {
        if (length < 0) throw new ArgumentOutOfRangeException(nameof(length));
        changes = new List<(int, int)>[length];
        for (int i = 0; i < length; i++) changes[i] = new List<(int, int)> { (0, 0) };
    }
    public void Set(int index, int value)
    {
        var list = changes[index];
        if (list[list.Count - 1].Id == snapId) list[list.Count - 1] = (snapId, value);
        else list.Add((snapId, value));
    }
    public int Snap() => snapId++;
    public int Get(int index, int snapshotId)
    {
        var list = changes[index]; int left = 0, right = list.Count;
        while (left < right)
        {
            int mid = left + (right - left) / 2;
            if (list[mid].Id <= snapshotId) left = mid + 1;
            else right = mid;
        }
        return list[left - 1].Value;
    }
}
```

**Complexity:** `O(1)` amortized `Set`, `O(1)` `Snap`, and `O(log c)` `Get` for `c` changes at an index.
