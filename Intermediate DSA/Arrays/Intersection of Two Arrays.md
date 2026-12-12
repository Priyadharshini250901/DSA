# Intersection of Two Arrays

## Problem

Return the sorted distinct values present in both integer arrays.

This is the distinct-element intersection variant named in the source.

## Approach

Store the first array's values in a set. Scan the second array, collecting values found in the set and removing them to keep the result unique.

## C# solution

```csharp
using System;
using System.Collections.Generic;

class ArrayIntersection {
    public int[] intersection(int[] first, int[] second) {
        HashSet<int> remaining = new HashSet<int>(first);
        List<int> result = new List<int>();
        foreach (int value in second) {
            if (remaining.Remove(value)) result.Add(value);
        }
        result.Sort();
        return result.ToArray();
    }
}
```

## Complexity

- Time: `O((n + m) log u)` for sorting `u` returned values.
- Extra space: `O(n + u)`.
