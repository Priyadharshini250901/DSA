# Add Binary Strings

## Problem
Add two non-negative binary numbers represented as strings and return their sum as a binary string.

## Approach
Process both strings from right to left, adding corresponding bits and a carry. This supports inputs larger than built-in integer types.

## C# solution
```csharp
using System;
using System.Text;

class AddBinaryStrings {
    static string add(string first, string second) {
        validate(first);
        validate(second);
        StringBuilder reversed = new StringBuilder();
        int i = first.Length - 1, j = second.Length - 1, carry = 0;

        while (i >= 0 || j >= 0 || carry != 0) {
            int sum = carry;
            if (i >= 0) sum += first[i--] - '0';
            if (j >= 0) sum += second[j--] - '0';
            reversed.Append((char) ('0' + (sum & 1)));
            carry = sum >>> 1;
        }
        char[] result = reversed.ToString().ToCharArray();
        Array.Reverse(result);
        return new string(result);
    }

    private static void validate(string value) {
        if (value == null || value.Length == 0)
            throw new ArgumentException("Binary strings must not be empty");
        for (int i = 0; i < value.Length; i++)
            if (value[i] != '0' && value[i] != '1')
                throw new ArgumentException("Input contains a non-binary digit");
    }
}
```

Example: `"1011" + "110" = "10001"`. Leading zeroes are accepted; the result is canonical.

## Complexity
- Time: `O(max(n, m))`
- Extra space: `O(max(n, m))` for the result.
