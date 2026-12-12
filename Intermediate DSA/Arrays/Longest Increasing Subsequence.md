# Longest Increasing Subsequence

## Problem

Return the length of the longest strictly increasing subsequence of an integer array. The chosen values need not be adjacent.

## Approach

Maintain the smallest possible tail for every subsequence length. Binary search finds where each value replaces or extends a tail.

## C# solution

```csharp
using System;

class LongestIncreasingSubsequence {
    public int lengthOfLIS(int[] values) {
        int[] tails = new int[values.Length];
        int length = 0;
        foreach (int value in values) {
            int index = Array.BinarySearch(tails, 0, length, value);
            if (index < 0) index = -index - 1;
            tails[index] = value;
            if (index == length) length++;
        }
        return length;
    }
}
```

## Complexity

- Time: `O(n log n)`.
- Extra space: `O(n)`.
