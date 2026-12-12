# String to Integer (atoi)

## Problem
Convert a string to a signed 32-bit integer: ignore leading whitespace, read an optional sign and consecutive decimal digits, and stop at the first non-digit. Return `0` if no digits are read and clamp overflow to the 32-bit integer range. This is the standard `atoi` contract assumed for the source heading.

## Approach
Skip leading whitespace, accumulate digits in a `long`, and clamp as soon as the signed bound is exceeded.

## C# solution
```csharp
using System;

public class StringToInteger
{
    public static int Atoi(string s)
    {
        if (string.IsNullOrEmpty(s)) return 0;
        int i = 0, sign = 1;
        while (i < s.Length && char.IsWhiteSpace(s[i])) i++;
        if (i < s.Length && (s[i] == '+' || s[i] == '-'))
        {
            if (s[i++] == '-') sign = -1;
        }

        long value = 0;
        while (i < s.Length && s[i] >= '0' && s[i] <= '9')
        {
            value = value * 10 + (s[i++] - '0');
            long signed = value * sign;
            if (signed > int.MaxValue) return int.MaxValue;
            if (signed < int.MinValue) return int.MinValue;
        }
        return (int)(value * sign);
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
