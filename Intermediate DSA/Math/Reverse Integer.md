# Reverse Integer

## Problem

Reverse the decimal digits of a signed 32-bit integer while preserving its sign. If the reversed value is outside the 32-bit signed range, return `0`.

The source only names the problem; the overflow behavior is the common interview contract.

## Approach

Build the result one digit at a time in a `long`, checking its range before returning.

## C# solution

```csharp
class ReverseInteger {
    public int reverse(int value) {
        long remaining = value;
        long reversed = 0;
        while (remaining != 0) {
            reversed = reversed * 10 + remaining % 10;
            remaining /= 10;
        }
        if (reversed < int.MinValue || reversed > int.MaxValue) return 0;
        return (int)reversed;
    }
}
```

## Complexity

- Time: `O(d)`, where `d` is the number of decimal digits.
- Extra space: `O(1)`.
