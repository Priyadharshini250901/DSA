# Count Factors

## Problem

Return the number of positive factors of a given integer `n`.

## Approach

Check divisor pairs up to `sqrt(n)`. A divisor smaller than the square root contributes two factors; a perfect-square root contributes one.

## C# solution

```csharp
using System;

class Solution {
    public int countFactors(int n) {
        if (n <= 0) {
            throw new ArgumentException("n must be positive");
        }

        int count = 0;
        for (int i = 1; i <= n / i; i++) {
            if (n % i == 0) {
                count += (i == n / i) ? 1 : 2;
            }
        }
        return count;
    }
}
```

Time: `O(sqrt(n))`; space: `O(1)`.
