# Count Even Numbers in a Range

## Problem

Answer multiple inclusive range queries asking how many even values occur in each range.

## Approach

Build a prefix count of even values. Subtract the counts immediately before and at the end of each query.

## C# solution

```csharp
using System;

class EvenRangeQueries {
    private readonly int[] prefix;

    public EvenRangeQueries(int[] values) {
        prefix = new int[values.Length + 1];
        for (int i = 0; i < values.Length; i++) {
            prefix[i + 1] = prefix[i] + ((values[i] % 2 == 0) ? 1 : 0);
        }
    }

    public int count(int left, int right) {
        if (left < 0 || right < left || right + 1 >= prefix.Length) {
            throw new IndexOutOfRangeException("invalid inclusive range");
        }
        return prefix[right + 1] - prefix[left];
    }
}
```

Preprocessing: `O(n)`; each query: `O(1)`.
