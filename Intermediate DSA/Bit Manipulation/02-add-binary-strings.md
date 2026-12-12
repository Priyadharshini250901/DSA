# Add Binary Strings

## Problem
Add two non-negative binary numbers represented as strings and return their sum as a binary string.

## Approach
Process both strings from right to left, adding corresponding bits and a carry. This supports inputs larger than built-in integer types.

## Java Solution
```java
class AddBinaryStrings {
    static String add(String first, String second) {
        validate(first);
        validate(second);
        StringBuilder reversed = new StringBuilder();
        int i = first.length() - 1, j = second.length() - 1, carry = 0;

        while (i >= 0 || j >= 0 || carry != 0) {
            int sum = carry;
            if (i >= 0) sum += first.charAt(i--) - '0';
            if (j >= 0) sum += second.charAt(j--) - '0';
            reversed.append((char) ('0' + (sum & 1)));
            carry = sum >>> 1;
        }
        return reversed.reverse().toString();
    }

    private static void validate(String value) {
        if (value == null || value.isEmpty())
            throw new IllegalArgumentException("Binary strings must not be empty");
        for (int i = 0; i < value.length(); i++)
            if (value.charAt(i) != '0' && value.charAt(i) != '1')
                throw new IllegalArgumentException("Input contains a non-binary digit");
    }
}
```

Example: `"1011" + "110" = "10001"`. Leading zeroes are accepted; the result is canonical.

## Complexity
- Time: `O(max(n, m))`
- Extra space: `O(max(n, m))` for the result.
