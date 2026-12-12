# Print Paths in Staircase

**Problem.** Return all sequences of jumps that climb exactly `n` stairs when each jump may cover one or two steps. The source provides only the title; this standard jump-size assumption is explicit.

**Approach.** Explore a one-step or two-step jump while the remaining height stays non-negative.

```csharp
using System;
using System.Collections.Generic;
using System.Text;

public class Solution
{
    public IList<string> StaircasePaths(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        var result = new List<string>();
        Build(n, new StringBuilder(), result);
        return result;
    }

    private void Build(int remaining, StringBuilder path, IList<string> result)
    {
        if (remaining == 0) { result.Add(path.ToString()); return; }
        if (remaining < 0) return;
        path.Append('1'); Build(remaining - 1, path, result); path.Length--;
        path.Append('2'); Build(remaining - 2, path, result); path.Length--;
    }
}
```

**Complexity:** `O(2^n)` time in the worst case, plus output; `O(n)` call-stack space.
