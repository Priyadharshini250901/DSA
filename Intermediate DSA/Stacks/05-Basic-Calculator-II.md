# Basic Calculator II

## Problem
Evaluate a string expression of non-negative integers and the operators `+`, `-`, `*`, `/`, with no parentheses. Division truncates toward zero.

## Approach
Track the pending sign/operator and the previous term. Multiplication and division update that term immediately; addition and subtraction commit it to the total.

## C# solution
```csharp
using System;

public class BasicCalculatorII
{
    public static int Calculate(string s)
    {
        long total = 0, last = 0, number = 0;
        char operation = '+';
        for (int i = 0; i <= s.Length; i++)
        {
            char c = i == s.Length ? '+' : s[i];
            if (i < s.Length && char.IsWhiteSpace(c)) continue;
            if (i < s.Length && char.IsDigit(c))
            {
                number = number * 10 + c - '0';
                continue;
            }
            switch (operation)
            {
                case '+': total += last; last = number; break;
                case '-': total += last; last = -number; break;
                case '*': last *= number; break;
                case '/': last /= number; break;
            }
            number = 0;
            operation = c;
        }
        return checked((int)(total + last));
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
