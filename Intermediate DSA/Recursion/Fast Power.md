# Fast Power

**Problem.** Compute `x^n` for a real `x` and integer exponent `n`. The source gives no constraints; this implementation returns a `double` and supports negative exponents.

**Approach.** Recursively compute the half power, square it, and multiply by `x` for odd exponents.

```csharp
using System;

public class Solution
{
    public double FastPower(double x, int n)
    {
        long exponent = n;
        if (exponent < 0)
        {
            x = 1.0 / x;
            exponent = -exponent;
        }
        return Power(x, exponent);
    }

    private double Power(double x, long n)
    {
        if (n == 0) return 1.0;
        double half = Power(x, n / 2);
        double square = half * half;
        return n % 2 == 0 ? square : square * x;
    }
}
```

**Complexity:** `O(log |n|)` time and call-stack space.
