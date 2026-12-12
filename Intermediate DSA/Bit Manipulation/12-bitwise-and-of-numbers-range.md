# Bitwise AND of a Number Range

## Problem

Given `0 <= left <= right`, return the bitwise AND of every integer in the inclusive range `[left, right]`.

## Approach

The range AND contains only the common leading bits of both endpoints. Right-shift them together until equal, then restore the removed zero bits.

## C# solution

```csharp
using System;

class BitwiseAndRange {
    public int rangeBitwiseAnd(int left, int right) {
        if (left < 0 || right < left)
            throw new ArgumentOutOfRangeException();
        int shifts = 0;
        while (left != right) {
            left >>= 1;
            right >>= 1;
            shifts++;
        }
        return left << shifts;
    }
}
```

## Complexity

- Time: `O(32)`, or `O(1)` for fixed-width integers.
- Extra space: `O(1)`.
