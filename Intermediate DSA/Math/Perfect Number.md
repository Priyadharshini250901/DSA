# Perfect Number

## Problem

Determine whether a positive integer equals the sum of its positive proper divisors (all positive divisors smaller than itself).

The source gives only the title; this is the standard number-theory definition.

## Approach

Sum divisor pairs up to the square root, counting a square root only once.

## C# solution

```csharp
using System;

class PerfectNumber {
    public bool isPerfect(int value) {
        if (value <= 1) return false;
        long sum = 1;
        for (int divisor = 2; divisor <= value / divisor; divisor++) {
            if (value % divisor != 0) continue;
            sum += divisor;
            int pair = value / divisor;
            if (pair != divisor) sum += pair;
        }
        return sum == value;
    }
}
```

## Complexity

- Time: `O(sqrt(n))`.
- Extra space: `O(1)`.
