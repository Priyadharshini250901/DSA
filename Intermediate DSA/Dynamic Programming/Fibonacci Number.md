# Fibonacci Number

**Problem.** Return the `n`th Fibonacci number, with `F(0)=0` and `F(1)=1`. The source also presents this as a recursion exercise; this file supplies the dynamic-programming solution for the DP section. The answer is assumed to fit in `long`.

**Approach.** Build from the two preceding values, retaining only the previous two states.

```csharp
using System;

public class Solution
{
    public long Fibonacci(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        long twoBack = 0, oneBack = 1;
        for (int i = 0; i < n; i++)
        {
            long current = twoBack + oneBack;
            twoBack = oneBack;
            oneBack = current;
        }
        return twoBack;
    }
}
```

**Complexity:** `O(n)` time and `O(1)` space.
