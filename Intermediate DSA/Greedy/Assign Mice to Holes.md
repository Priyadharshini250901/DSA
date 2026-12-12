# Assign Mice to Holes

**Problem.** Given equal-length arrays of mouse and hole positions, assign one mouse to each hole to minimize the maximum travel distance. The source gives no constraints.

**Approach.** Sort both position arrays and pair corresponding positions.

```csharp
using System;

public class Solution
{
    public long MinimumTime(int[] mice, int[] holes)
    {
        if (mice == null || holes == null || mice.Length != holes.Length)
            throw new ArgumentException("Position arrays must have equal lengths.");
        Array.Sort(mice); Array.Sort(holes);
        long answer = 0;
        for (int i = 0; i < mice.Length; i++)
            answer = Math.Max(answer, Math.Abs((long)mice[i] - holes[i]));
        return answer;
    }
}
```

**Complexity:** `O(n log n)` time and `O(1)` extra space (sorting in place).
