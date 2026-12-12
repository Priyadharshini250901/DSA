# Prefix to Infix Conversion

## Problem
Convert a valid prefix expression with single-character operands and binary operators `+`, `-`, `*`, `/`, `^` to a parenthesized infix expression.

## Approach
Scan tokens from right to left. For each operator, combine the top two expression strings as `(left operator right)`.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class PrefixToInfix
{
    public static string Convert(string expression)
    {
        var stack = new Stack<string>();
        for (int i = expression.Length - 1; i >= 0; i--)
        {
            char c = expression[i];
            if (char.IsWhiteSpace(c)) continue;
            if (char.IsLetterOrDigit(c)) stack.Push(c.ToString());
            else
            {
                string left = stack.Pop(), right = stack.Pop();
                stack.Push("(" + left + c + right + ")");
            }
        }
        if (stack.Count != 1) throw new ArgumentException("Malformed expression.");
        return stack.Pop();
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
