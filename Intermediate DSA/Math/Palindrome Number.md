# Palindrome Number

## Problem

Determine whether a non-negative integer reads the same forward and backward in decimal.

The source names the problem without a full contract; negative values are assumed not to be palindromes.

## Approach

Reverse only the lower half of the digits. Compare the halves directly for even-length values and discard the middle digit for odd-length values.

## C# solution

```csharp
class PalindromeNumber {
    public bool isPalindrome(int value) {
        if (value < 0 || (value % 10 == 0 && value != 0)) return false;
        int reversedHalf = 0;
        while (value > reversedHalf) {
            reversedHalf = reversedHalf * 10 + value % 10;
            value /= 10;
        }
        return value == reversedHalf || value == reversedHalf / 10;
    }
}
```

## Complexity

- Time: `O(d)`, where `d` is the number of decimal digits.
- Extra space: `O(1)`.
