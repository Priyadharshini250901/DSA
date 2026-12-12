# Linear Search: Multiple Occurrences

## Problem

Return all indices at which a target occurs in an array. The source gives the problem title but not the exact result format; this solution returns zero-based indices.

## Approach

Inspect each element once and append its index when it matches the target.

## C# solution

```csharp
using System.Collections.Generic;

class LinearSearchOccurrences {
    public List<int> findAll(int[] values, int target) {
        List<int> indices = new List<int>();
        for (int i = 0; i < values.Length; i++) {
            if (values[i] == target) indices.Add(i);
        }
        return indices;
    }
}
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(k)` for `k` matching indices.
