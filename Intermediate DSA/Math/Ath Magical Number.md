# Ath Magical Number

## Problem

Given positive integers `a`, `b`, and `n`, return the `n`th positive integer divisible by `a` or `b`, modulo `1_000_000_007`.

The source names the problem but omits its parameters and contract; this uses the common “nth magical number” formulation.

## Approach

Binary-search the answer. Count multiples of either divisor with inclusion-exclusion, subtracting multiples of their least common multiple.

## C# solution

```csharp
using System;

class AthMagicalNumber {
    private const long Mod = 1_000_000_007L;

    public int find(int n, int a, int b) {
        if (n <= 0 || a <= 0 || b <= 0)
            throw new ArgumentOutOfRangeException();
        long lcm = (long)a / gcd(a, b) * b;
        long left = 1, right = (long)n * Math.Min(a, b);
        while (left < right) {
            long middle = left + (right - left) / 2;
            long count = middle / a + middle / b - middle / lcm;
            if (count >= n) right = middle;
            else left = middle + 1;
        }
        return (int)(left % Mod);
    }

    private int gcd(int a, int b) {
        while (b != 0) {
            int remainder = a % b;
            a = b;
            b = remainder;
        }
        return a;
    }
}
```

## Complexity

- Time: `O(log(n × min(a, b)))`.
- Extra space: `O(1)`.
