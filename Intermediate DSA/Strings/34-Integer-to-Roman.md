# Integer to Roman

## Problem
Convert an integer to its standard Roman numeral representation. Assume the input is in the usual range `1`–`3999`, since the source heading gives no range.

## Approach
Process Roman values from largest to smallest, including subtractive pairs such as `CM` and `IV`; append each symbol while its value fits into the remaining number.

## C# solution
```csharp
using System;
using System.Text;

public class IntegerToRoman
{
    public static string Convert(int number)
    {
        if (number < 1 || number > 3999) throw new ArgumentOutOfRangeException(nameof(number));
        int[] values = { 1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1 };
        string[] symbols = { "M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I" };
        var result = new StringBuilder();
        for (int i = 0; i < values.Length; i++)
            while (number >= values[i])
            {
                result.Append(symbols[i]);
                number -= values[i];
            }
        return result.ToString();
    }
}
```

## Complexity
- Time: `O(1)` for the bounded Roman numeral range
- Extra space: `O(1)` excluding the returned string.
