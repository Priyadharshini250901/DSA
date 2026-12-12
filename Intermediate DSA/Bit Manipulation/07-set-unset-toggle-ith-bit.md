# Set, Unset, and Toggle the i-th Bit

## Problem
Set a bit to `1`, unset it to `0`, or toggle it at a given zero-based bit index of a C# `int`.

## Approach
Build a mask with `1 << bitIndex`. OR sets the bit, AND with the complemented mask clears it, and XOR toggles it. Valid indices are `0` through `31`.

## C# solution
```csharp
using System;

class BitAtIndex {
    static int set(int value, int bitIndex) {
        return value | mask(bitIndex);
    }

    static int unset(int value, int bitIndex) {
        return value & ~mask(bitIndex);
    }

    static int toggle(int value, int bitIndex) {
        return value ^ mask(bitIndex);
    }

    private static int mask(int bitIndex) {
        if (bitIndex < 0 || bitIndex >= 32)
            throw new ArgumentException("Bit index must be in [0, 31]");
        return 1 << bitIndex;
    }
}
```

Example: for `value = 8` (`1000₂`), setting bit `0` gives `9`, unsetting bit `3` gives `0`, and toggling bit `2` gives `12`.

## Complexity
- Time: `O(1)`
- Extra space: `O(1)`.
