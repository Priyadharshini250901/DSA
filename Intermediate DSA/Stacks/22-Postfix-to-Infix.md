# Postfix to Infix Conversion

## Problem
Convert a valid postfix expression with single-character operands and binary operators to a fully parenthesized infix expression.

## Approach
Scan left to right. On an operator, pop the right and left expressions and push their parenthesized infix combination.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class PostfixToInfix
{
    public static string Convert(string expression)
    {
        var stack = new Stack<string>();
        foreach (char c in expression)
        {
            if (char.IsWhiteSpace(c)) continue;
            if (char.IsLetterOrDigit(c)) stack.Push(c.ToString());
            else
            {
                string right = stack.Pop(), left = stack.Pop();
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
