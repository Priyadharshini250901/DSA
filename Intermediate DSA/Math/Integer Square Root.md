# Integer Square Root

## Problem

For a non-negative integer `n`, return the greatest integer `r` such that `r * r <= n`.

## Approach

Binary-search the answer and compare `middle` with `n / middle` to avoid multiplication overflow.

## C# solution

```csharp
using System;

class IntegerSquareRoot {
    public int floorSqrt(int n) {
        if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
        int left = 0, right = Math.Min(n, 46340), answer = 0;
        while (left <= right) {
            int middle = left + (right - left) / 2;
            if (middle == 0 || middle <= n / middle) {
                answer = middle;
                left = middle + 1;
            } else {
                right = middle - 1;
            }
        }
        return answer;
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
