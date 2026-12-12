# Power of Two

## Problem

Determine whether an integer is an exact power of two, including `2^0 = 1`.

## Approach

A positive power of two has exactly one set bit. Clearing its lowest set bit must therefore produce zero.

## C# solution

```csharp
class PowerOfTwo {
    public bool isPowerOfTwo(int value) {
        return value > 0 && (value & (value - 1)) == 0;
    }
}
```

## Complexity

- Time: `O(1)` for a fixed-width integer.
- Extra space: `O(1)`.
