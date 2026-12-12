# Mean of a Range in an Array

## Problem

Given an integer array and inclusive range queries `[left, right]`, return the arithmetic mean of the values in each range.

The source names the problem without specifying rounding. This solution returns the exact mean as a `double`.

## Approach

Precompute prefix sums. Each query obtains its range sum in constant time and divides by the range length.

## C# solution

```csharp
using System;

class RangeMeans {
    private readonly long[] prefix;

    public RangeMeans(int[] values) {
        prefix = new long[values.Length + 1];
        for (int i = 0; i < values.Length; i++)
            prefix[i + 1] = prefix[i] + values[i];
    }

    public double mean(int left, int right) {
        if (left < 0 || right < left || right + 1 >= prefix.Length)
            throw new ArgumentOutOfRangeException();
        return (double)(prefix[right + 1] - prefix[left]) / (right - left + 1);
    }
}
```

## Complexity

- Preprocessing: `O(n)` time and space.
- Each query: `O(1)` time.
