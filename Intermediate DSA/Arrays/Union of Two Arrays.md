# Union of Two Arrays

## Problem

Return the sorted set of distinct values that appear in either of two integer arrays.

The source discusses both set and sorted-array variants. This solution returns unique values regardless of whether inputs are sorted.

## Approach

Insert values from both arrays into a set, then sort the resulting distinct values.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class ArrayUnion {
    public int[] union(int[] first, int[] second) {
        HashSet<int> values = new HashSet<int>();
        foreach (int value in first) values.Add(value);
        foreach (int value in second) values.Add(value);
        int[] result = new int[values.Count];
        values.CopyTo(result);
        Array.Sort(result);
        return result;
    }
}
```

## Complexity

- Time: `O((n + m) log(n + m))`.
- Extra space: `O(n + m)`.
