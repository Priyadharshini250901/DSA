# Counting Sort with Negative Numbers

## Problem

Sort an integer array in ascending order using counting sort, including when values may be negative.

## Approach

Count occurrences using an offset from the minimum value, then write each value back according to its frequency.

## C# solution

```csharp
using System;

class CountingSort {
    public void sort(int[] values) {
        if (values.Length < 2) return;
        int minimum = values[0], maximum = values[0];
        foreach (int value in values) {
            minimum = Math.Min(minimum, value);
            maximum = Math.Max(maximum, value);
        }
        long range = (long)maximum - minimum + 1;
        if (range > int.MaxValue)
            throw new ArgumentException("Value range is too large for counting sort.");
        int[] counts = new int[(int)range];
        foreach (int value in values) counts[(int)((long)value - minimum)]++;
        int index = 0;
        for (int offset = 0; offset < counts.Length; offset++)
            for (int copies = counts[offset]; copies > 0; copies--)
                values[index++] = (int)((long)minimum + offset);
    }
}
```

## Complexity

- Time: `O(n + R)`, where `R` is the value range.
- Extra space: `O(R)`.
