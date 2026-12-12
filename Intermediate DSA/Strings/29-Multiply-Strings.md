# Multiply Strings

## Problem
Multiply two non-negative decimal integers supplied as strings and return their product as a decimal string, without parsing either complete operand as a built-in integer.

## Approach
Use grade-school multiplication. Each pair of digits contributes to positions `i + j` and `i + j + 1` in an integer array; normalize carries and strip leading zeroes.

## C# solution
```csharp
using System;
using System.Text;

public class MultiplyStrings
{
    public static string Multiply(string a, string b)
    {
        if (a == null || b == null) throw new ArgumentNullException();
        if (a.Length == 0 || b.Length == 0) throw new ArgumentException("Operands must not be empty.");
        foreach (char c in a + b)
            if (c < '0' || c > '9') throw new ArgumentException("Operands must be non-negative decimal digits.");
        if (a == "0" || b == "0") return "0";

        int[] digits = new int[a.Length + b.Length];
        for (int i = a.Length - 1; i >= 0; i--)
        {
            int carry = 0;
            for (int j = b.Length - 1; j >= 0; j--)
            {
                int position = i + j + 1;
                int sum = digits[position] + (a[i] - '0') * (b[j] - '0') + carry;
                digits[position] = sum % 10;
                carry = sum / 10;
            }
            digits[i] += carry;
        }

        int first = 0;
        while (first < digits.Length - 1 && digits[first] == 0) first++;
        var result = new StringBuilder(digits.Length - first);
        for (int i = first; i < digits.Length; i++) result.Append((char)('0' + digits[i]));
        return result.ToString();
    }
}
```

## Complexity
- Time: `O(nm)`
- Extra space: `O(n + m)`
