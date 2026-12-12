# Noble Integer

## Problem

Find whether an array contains a value `x` such that exactly `x` array elements are strictly greater than `x`.

## Approach

Sort the array and inspect each distinct value. At index `i`, the number of greater values is `n-i-1`.

## C# solution

```csharp
using System;

class Solution {
    public bool hasNobleInteger(int[] a) {
        Array.Sort(a);
        for (int i = 0; i < a.Length; i++) {
            if (i + 1 < a.Length && a[i] == a[i + 1]) continue;
            if (a[i] == a.Length - i - 1) return true;
        }
        return false;
    }
}
```

Time: `O(n log n)`; space: depends on sorting.
