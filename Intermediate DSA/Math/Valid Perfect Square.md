# Valid Perfect Square

## Problem

Determine whether a non-negative integer is the square of an integer without using a square-root library function.

## Approach

Binary-search possible roots and compare the square using `long` arithmetic.

## C# solution

```csharp
using System;

class ValidPerfectSquare {
    public bool isPerfectSquare(int value) {
        if (value < 0) return false;
        long left = 0, right = value;
        while (left <= right) {
            long middle = left + (right - left) / 2;
            long square = middle * middle;
            if (square == value) return true;
            if (square < value) left = middle + 1;
            else right = middle - 1;
        }
        return false;
    }
}
```

## Complexity

- Time: `O(log n)`.
- Extra space: `O(1)`.
