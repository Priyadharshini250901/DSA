# Sum of Digits

**Problem.** Return the sum of the decimal digits of an integer. The source does not specify a signed-number contract; this implementation sums digits of the absolute value.

**Approach.** Remove the last digit and add it to the recursive result.

```csharp
using System;

public class Solution
{
    public int SumOfDigits(long n)
    {
        n = Math.Abs(n);
        return n < 10 ? (int)n : (int)(n % 10) + SumOfDigits(n / 10);
    }
}
```

**Complexity:** `O(d)` time and `O(d)` call-stack space for `d` digits.
