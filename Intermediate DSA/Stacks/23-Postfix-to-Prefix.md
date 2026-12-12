# Postfix to Prefix Conversion

## Problem
Convert a valid postfix expression with single-character operands and binary operators to prefix notation.

## Approach
Scan left to right. Combine the two top expressions as `operator + left + right`.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class PostfixToPrefix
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
                stack.Push(c + left + right);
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
