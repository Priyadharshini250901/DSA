# Russian Doll Envelopes

## Problem

Given envelope widths and heights, return the maximum number that can be nested. Both width and height must increase strictly.

## Approach

Sort by width ascending and, for equal widths, height descending. Then find a strictly increasing subsequence of heights; descending ties prevent equal-width envelopes from nesting.

## C# solution

```csharp
using System;

class RussianDollEnvelopes {
    public int maximumNesting(int[][] envelopes) {
        int[][] sorted = (int[][])envelopes.Clone();
        Array.Sort(sorted, (a, b) => {
            int byWidth = a[0].CompareTo(b[0]);
            return byWidth != 0 ? byWidth : b[1].CompareTo(a[1]);
        });
        int[] tails = new int[sorted.Length];
        int length = 0;
        foreach (int[] envelope in sorted) {
            if (envelope == null || envelope.Length != 2)
                throw new ArgumentException("Each envelope must have width and height.");
            int index = Array.BinarySearch(tails, 0, length, envelope[1]);
            if (index < 0) index = -index - 1;
            tails[index] = envelope[1];
            if (index == length) length++;
        }
        return length;
    }
}
```

## Complexity

- Time: `O(n log n)`.
- Extra space: `O(n)`.
