# Pow(x, n)

## Problem

Compute `x` raised to an integer exponent `n`, including negative exponents.

## Approach

Use exponentiation by squaring. Widen the exponent before negating so `int.MinValue` is handled safely.

## C# solution

```csharp
class Power {
    public double pow(double x, int n) {
        long exponent = n;
        if (exponent < 0) {
            x = 1.0 / x;
            exponent = -exponent;
        }
        double result = 1.0;
        while (exponent > 0) {
            if ((exponent & 1L) != 0) result *= x;
            x *= x;
            exponent >>= 1;
        }
        return result;
    }
}
```

## Complexity

- Time: `O(log |n|)`.
- Extra space: `O(1)`.
