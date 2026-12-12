# Range Sum Queries

## Problem

Preprocess an array so the sum of any inclusive range `[left, right]` can be returned efficiently.

## Approach

Store cumulative sums with an extra leading zero. The query result is `prefix[right + 1] - prefix[left]`.

## C# solution

```csharp
using System;

class NumArray {
    private readonly long[] prefix;

    public NumArray(int[] values) {
        prefix = new long[values.Length + 1];
        for (int i = 0; i < values.Length; i++) {
            prefix[i + 1] = prefix[i] + values[i];
        }
    }

    public long sumRange(int left, int right) {
        if (left < 0 || right < left || right + 1 >= prefix.Length) {
            throw new IndexOutOfRangeException("invalid range");
        }
        return prefix[right + 1] - prefix[left];
    }
}
```

Preprocessing: `O(n)` time and space; each query: `O(1)`.
