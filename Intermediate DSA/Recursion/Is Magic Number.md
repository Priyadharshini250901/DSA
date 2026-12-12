# Is Magic?

**Problem.** Return whether repeatedly summing the digits of a positive integer eventually gives `1`. The source gives only the title; this is the standard “magic number” digit-sum interpretation.

**Approach.** Recursively reduce the digit sum until one digit remains.

```csharp
using System;

public class Solution
{
    public bool IsMagic(int n)
    {
        if (n <= 0) throw new ArgumentOutOfRangeException(nameof(n));
        if (n < 10) return n == 1;
        return IsMagic(SumDigits(n));
    }

    private int SumDigits(int n) =>
        n == 0 ? 0 : n % 10 + SumDigits(n / 10);
}
```

**Complexity:** `O(d)` time and `O(d)` call-stack space for `d` digits.
