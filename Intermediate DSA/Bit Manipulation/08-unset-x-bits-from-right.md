# Unset x Bits from the Right

## Problem
Clear the lowest `x` bit positions of a 32-bit integer, where `x` is from `0` through `32`.

## Approach
Keep all bits at positions `x` and above, and clear the lower positions. Handle `x = 32` separately because C# masks shift distances modulo 32.

## C# solution
```csharp
using System;

class UnsetXBitsFromRight {
    static int clearLowestPositions(int value, int x) {
        if (x < 0 || x > 32)
            throw new ArgumentException("x must be in [0, 32]");
        if (x == 32) return 0;
        return value & (-1 << x);
    }
}
```

Example: `clearLowestPositions(0b110111, 3)` returns `0b110000`. This clears bit positions, not merely the first `x` bits that happen to be set.

## Complexity
- Time: `O(1)`
- Extra space: `O(1)`.
