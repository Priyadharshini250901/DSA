# Reverse Bits

## Problem

Reverse the order of all 32 bits in an unsigned 32-bit integer and return the resulting 32-bit value.

## Approach

Shift one bit at a time from the input into the low end of the result.

## C# solution

```csharp
class ReverseBits {
    public uint reverse(uint value) {
        uint result = 0;
        for (int i = 0; i < 32; i++) {
            result = (result << 1) | (value & 1U);
            value >>= 1;
        }
        return result;
    }
}
```

## Complexity

- Time: `O(1)` for a fixed 32-bit input.
- Extra space: `O(1)`.
