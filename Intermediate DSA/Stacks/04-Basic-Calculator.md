# Basic Calculator

## Problem
Evaluate an expression containing non-negative integers, `+`, `-`, parentheses, and whitespace. Unary signs are allowed.

## Approach
Scan once while accumulating the current number. Keep the enclosing result and sign on a stack when entering parentheses, then restore them when leaving.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class BasicCalculator
{
    public static int Calculate(string s)
    {
        int result = 0, number = 0, sign = 1;
        var stack = new Stack<int>();
        for (int i = 0; i < s.Length; i++)
        {
            char c = s[i];
            if (char.IsDigit(c)) number = number * 10 + c - '0';
            else if (c == '+') { result += sign * number; number = 0; sign = 1; }
            else if (c == '-') { result += sign * number; number = 0; sign = -1; }
            else if (c == '(') { stack.Push(result); stack.Push(sign); result = 0; sign = 1; }
            else if (c == ')')
            {
                result += sign * number;
                number = 0;
                result *= stack.Pop();
                result += stack.Pop();
            }
        }
        return result + sign * number;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)` for nested parentheses.
