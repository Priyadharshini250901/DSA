# Check Whether an Array Is a Subset

## Problem

Check whether every element in `b` occurs in `a`. Duplicates in `b` require matching multiplicities in `a`.

## Approach

Count values from the first array, then consume one occurrence for every value in the second.

## C# solution

```csharp
using System.Collections.Generic;

class Solution {
    public bool isSubset(int[] a, int[] b) {
        Dictionary<int, int> counts = new();
        foreach (int value  in a) counts[value] = counts.GetValueOrDefault(value) + 1;

        foreach (int value  in b) {
            int count = counts.GetValueOrDefault(value, 0);
            if (count == 0) return false;
            counts[value] = count - 1;
        }
        return true;
    }
}
```

Time: `O(n + m)` average; space: `O(u)`, where `u` is the number of distinct values in `a`.
