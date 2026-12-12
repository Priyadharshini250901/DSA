# Find Factorial

**Problem.** Given a non-negative integer `n`, return `n!`, with `0! = 1`. The source gives no constraints; this standard contract uses `long` and assumes the result fits.

**Approach.** Multiply `n` by the factorial of `n - 1`; stop at zero.

```csharp
using System;

public class Solution
{
    public long Factorial(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        return n <= 1 ? 1 : n * Factorial(n - 1);
    }
}
```

**Complexity:** `O(n)` time and `O(n)` call-stack space.
