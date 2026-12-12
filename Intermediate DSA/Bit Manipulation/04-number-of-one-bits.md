# Number of 1 Bits

## Problem
Count the set bits (bits equal to `1`) in an integer's 32-bit representation.

## Approach
Use `BitOperations.PopCount`, which counts the ones in the complete two's-complement bit pattern. A negative value is therefore counted across all 32 bits.

## C# solution
```csharp
using System.Numerics;

class NumberOfOneBits {
    static int count(int value) {
        return BitOperations.PopCount(unchecked((uint)value));
    }
}
```

Example: `count(11)` is `3`; `count(-1)` is `32`.

## Complexity
- Time: `O(1)` for a fixed-width `int`.
- Extra space: `O(1)`.
