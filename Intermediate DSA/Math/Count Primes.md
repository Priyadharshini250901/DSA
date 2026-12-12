# Count Primes

## Problem

Return the number of prime integers strictly less than `n`.

## Approach

Use the Sieve of Eratosthenes. When a prime is found, mark its multiples starting from its square.

## C# solution

```csharp
using System;

class CountPrimes {
    public int countBelow(int n) {
        if (n <= 2) return 0;
        bool[] composite = new bool[n];
        for (int p = 2; p <= (n - 1) / p; p++) {
            if (composite[p]) continue;
            for (long multiple = (long)p * p; multiple < n; multiple += p)
                composite[(int)multiple] = true;
        }
        int count = 0;
        for (int value = 2; value < n; value++)
            if (!composite[value]) count++;
        return count;
    }
}
```

## Complexity

- Time: `O(n log log n)`.
- Extra space: `O(n)`.
