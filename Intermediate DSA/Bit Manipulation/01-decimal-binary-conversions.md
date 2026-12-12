# Decimal and Binary Conversions

## Problem
Convert a signed decimal `long` to a base-2 string and parse a signed base-2 string as a decimal `long`.

## Approach
.NET's radix-aware conversion methods handle conversion, range checks, and invalid input. A minus sign denotes a negative value; this is signed notation, not a fixed-width two's-complement bit string.

## C# solution
```csharp
using System;

class DecimalBinaryConversions {
    static string decimalToBinary(long value) {
        return Convert.ToString(value, 2);
    }

    static long binaryToDecimal(string binary) {
        if (binary == null || binary.Length == 0)
            throw new ArgumentException("Binary string must not be empty");
        return Convert.ToInt64(binary, 2);
    }
}
```

Example: `decimalToBinary(13)` is `"1101"`; `binaryToDecimal("-110")` is `-6`. Invalid digits and values outside the `long` range throw `NumberFormatException`.

## Complexity
- Time: `O(b)` where `b` is the number of bits/digits.
- Extra space: `O(b)` for the converted string.
