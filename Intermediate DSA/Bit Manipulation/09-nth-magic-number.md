# Nth Magic Number

## Problem
Find the `n`th magic number, where the sequence is formed by representing positive `n` in binary and replacing each `1` at position `k` (starting at 1) with `5^k`, then summing.

## Approach
Process `n`'s bits from least significant to most significant. Add the corresponding power of five for each set bit. `BigInteger` avoids overflow for large results.

## Java Solution
```java
import java.math.BigInteger;

class NthMagicNumber {
    static BigInteger find(long n) {
        if (n <= 0) throw new IllegalArgumentException("n must be positive");
        BigInteger result = BigInteger.ZERO;
        BigInteger power = BigInteger.valueOf(5);

        while (n > 0) {
            if ((n & 1L) != 0) result = result.add(power);
            n >>>= 1;
            if (n > 0) power = power.multiply(BigInteger.valueOf(5));
        }
        return result;
    }
}
```

Example: `n = 5` is `101₂`, so the magic number is `5¹ + 5³ = 130`. The first values are `5, 25, 30, 125, 130`.

## Complexity
- Time: `O(log n)` arithmetic steps, excluding big-integer arithmetic cost.
- Extra space: `O(log n)` bits for the result.
