# Count Integers in a Range

## Problem

Find how many integers lie in a range with independently inclusive or exclusive endpoints.

## Answer

For integer endpoints `a <= b`, the count is
`b - a + 1 - (startExclusive ? 1 : 0) - (endExclusive ? 1 : 0)`.
Thus `[a,b]` has `b-a+1`, `[a,b)` and `(a,b]` have `b-a`, and `(a,b)` has `b-a-1` (clamped to zero for an empty range).

```csharp
using System;

class Solution {
    public long countIntegers(long a, long b,
                              bool startExclusive, bool endExclusive) {
        if (a > b) {
            return 0;
        }
        long count = b - a + 1;
        if (startExclusive) count--;
        if (endExclusive) count--;
        return Math.Max(0, count);
    }
}
```

Time: `O(1)`; space: `O(1)`.
