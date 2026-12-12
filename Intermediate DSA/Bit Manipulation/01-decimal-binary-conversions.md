# Decimal and Binary Conversions

## Problem
Convert a signed decimal `long` to a base-2 string and parse a signed base-2 string as a decimal `long`.

## Approach
Java's radix-aware `Long` methods handle conversion, range checks, and invalid input. A minus sign denotes a negative value; this is signed notation, not a fixed-width two's-complement bit string.

## Java Solution
```java
class DecimalBinaryConversions {
    static String decimalToBinary(long value) {
        return Long.toString(value, 2);
    }

    static long binaryToDecimal(String binary) {
        if (binary == null || binary.isEmpty())
            throw new IllegalArgumentException("Binary string must not be empty");
        return Long.parseLong(binary, 2);
    }
}
```

Example: `decimalToBinary(13)` is `"1101"`; `binaryToDecimal("-110")` is `-6`. Invalid digits and values outside the `long` range throw `NumberFormatException`.

## Complexity
- Time: `O(b)` where `b` is the number of bits/digits.
- Extra space: `O(b)` for the converted string.
