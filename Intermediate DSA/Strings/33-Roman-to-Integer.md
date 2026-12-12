# Roman to Integer

## Problem
Convert a valid Roman numeral to its integer value. A symbol preceding a larger-valued symbol is subtracted (for example, `IV = 4`); otherwise its value is added. Assume valid numerals in the standard range `1`–`3999`.

## Approach
Scan from right to left. Subtract a value when it is smaller than the largest value already seen; otherwise add it and update that largest value.

## C# solution
```csharp
using System;

public class RomanToInteger
{
    private static int Value(char c) => c switch
    {
        'I' => 1, 'V' => 5, 'X' => 10, 'L' => 50,
        'C' => 100, 'D' => 500, 'M' => 1000,
        _ => throw new ArgumentException("Invalid Roman numeral symbol.")
    };

    public static int Convert(string s)
    {
        if (string.IsNullOrEmpty(s)) return 0;
        int total = 0, largestToRight = 0;
        for (int i = s.Length - 1; i >= 0; i--)
        {
            int value = Value(s[i]);
            if (value < largestToRight) total -= value;
            else
            {
                total += value;
                largestToRight = value;
            }
        }
        return total;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
