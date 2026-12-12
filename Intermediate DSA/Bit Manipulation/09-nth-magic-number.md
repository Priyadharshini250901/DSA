# Nth Magic Number

## Problem
Find the `n`th magic number, where the sequence is formed by representing positive `n` in binary and replacing each `1` at position `k` (starting at 1) with `5^k`, then summing.

## Approach
Process `n`'s bits from least significant to most significant. Add the corresponding power of five for each set bit. `BigInteger` avoids overflow for large results.

## C# solution
```csharp
using System;
using System.Numerics;

class NthMagicNumber {
    static BigInteger Find(long n) {
        if (n <= 0) throw new ArgumentException("n must be positive");
        BigInteger result = BigInteger.Zero;
        BigInteger power = new BigInteger(5);

        while (n > 0) {
            if ((n & 1L) != 0) result += power;
            n >>>= 1;
            if (n > 0) power *= new BigInteger(5);
        }
        return result;
    }
}
```

Example: `n = 5` is `101₂`, so the magic number is `5¹ + 5³ = 130`. The first values are `5, 25, 30, 125, 130`.

## Complexity
- Time: `O(log n)` arithmetic steps, excluding big-integer arithmetic cost.
- Extra space: `O(log n)` bits for the result.
