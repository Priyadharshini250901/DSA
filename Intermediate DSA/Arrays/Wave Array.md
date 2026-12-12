# Wave Array

## Problem

Rearrange an array so it follows `a[0] >= a[1] <= a[2] >= a[3] ...`. If multiple arrangements are possible, any valid one is acceptable.

## Approach

Sort the values and swap each adjacent pair starting at index zero. This yields a valid wave, including arrays with duplicates.

## C# solution

```csharp
using System;

class WaveArray {
    public int[] arrange(int[] input) {
        int[] values = (int[])input.Clone();
        Array.Sort(values);
        for (int i = 0; i + 1 < values.Length; i += 2) {
            int temporary = values[i];
            values[i] = values[i + 1];
            values[i + 1] = temporary;
        }
        return values;
    }
}
```

## Complexity

- Time: `O(n log n)`.
- Extra space: `O(n)` for the output.
