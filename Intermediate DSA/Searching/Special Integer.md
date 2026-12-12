# Special Integer

**Problem.** Given an integer array and limit `B`, return the maximum length of a contiguous subarray whose average is at most `B`. The source gives only the title; this is the standard “Special Integer” contract.

**Approach.** Transform each value to `A[i] - B`; a qualifying subarray then has transformed sum at most zero. A monotone stack of prefix-maximum indices and a reverse scan finds the longest such interval in linear time.

```csharp
using System;
using System.Collections.Generic;

public class Solution
{
    public int SpecialInteger(int[] values, int limit)
    {
        if (values == null) throw new ArgumentNullException(nameof(values));
        var prefix = new long[values.Length + 1];
        for (int i = 0; i < values.Length; i++)
        {
            prefix[i + 1] = prefix[i] + values[i] - (long)limit;
        }
        var candidates = new Stack<int>();
        for (int i = 0; i < prefix.Length; i++)
            if (candidates.Count == 0 || prefix[i] > prefix[candidates.Peek()]) candidates.Push(i);
        int best = 0;
        for (int end = values.Length; end >= 0; end--)
        {
            while (candidates.Count > 0 && candidates.Peek() >= end) candidates.Pop();
            while (candidates.Count > 0 && prefix[end] <= prefix[candidates.Peek()])
                best = Math.Max(best, end - candidates.Pop());
        }
        return best;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` extra space.
