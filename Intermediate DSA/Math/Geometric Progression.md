# Geometric Progression

## Problem

For first term `a`, common ratio `r`, and positive term count `n`, compute the `n`th term and the sum of the first `n` terms.

## Approach

Use `a * r^(n-1)` for the term. The finite sum is `a * (r^n - 1) / (r - 1)` when `r != 1`; for `r == 1`, it is `a*n`.

## C# solution

```csharp
using System;

class Solution {
    public double nthTerm(double a, double r, int n) {
        if (n < 1) throw new ArgumentException("n must be positive");
        return a * Math.Pow(r, n - 1);
    }

    public double sumFirstN(double a, double r, int n) {
        if (n < 0) throw new ArgumentException("n cannot be negative");
        if (r == 1.0) return a * n;
        return a * (Math.Pow(r, n) - 1) / (r - 1);
    }
}
```

Time: `O(1)` per calculation; space: `O(1)`.
