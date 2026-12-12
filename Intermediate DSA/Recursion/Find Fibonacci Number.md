# Find Fibonacci Number

**Problem.** Return the `n`th Fibonacci number, with `F(0) = 0` and `F(1) = 1`. The source does not specify constraints; this recursive contract assumes the answer fits in `long`.

**Approach.** Apply the recurrence `F(n) = F(n - 1) + F(n - 2)`.

```csharp
using System;

public class Solution
{
    public long Fibonacci(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        if (n < 2) return n;
        return Fibonacci(n - 1) + Fibonacci(n - 2);
    }
}
```

**Complexity:** `O(2^n)` time and `O(n)` call-stack space.
