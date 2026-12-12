# Add Digits

**Problem.** Repeatedly add the decimal digits of a non-negative integer until one digit remains, then return it. The source gives no constraints.

**Approach.** Recursively sum the digits while the value has more than one digit.

```csharp
using System;

public class Solution
{
    public int AddDigits(int n)
    {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        if (n < 10) return n;
        return AddDigits(SumOnce(n));
    }

    private int SumOnce(int n) =>
        n == 0 ? 0 : n % 10 + SumOnce(n / 10);
}
```

**Complexity:** `O(d)` time and `O(d)` call-stack space, where `d` is the input's digit count.
