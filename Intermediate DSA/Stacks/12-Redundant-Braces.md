# Redundant Braces

## Problem
Given a valid arithmetic expression containing single-letter operands, operators, and parentheses, determine whether any pair of parentheses is redundant (contains no operator).

## Approach
When a closing parenthesis is reached, scan back to its matching opening parenthesis. At least one operator must occur inside each pair.

## C# solution
```csharp
using System.Collections.Generic;

public class RedundantBraces
{
    public static bool HasRedundantBraces(string expression)
    {
        var stack = new Stack<char>();
        foreach (char c in expression)
        {
            if (c == ')')
            {
                bool hasOperator = false;
                while (stack.Count > 0 && stack.Peek() != '(')
                {
                    char inside = stack.Pop();
                    if (inside == '+' || inside == '-' || inside == '*' || inside == '/') hasOperator = true;
                }
                if (stack.Count > 0) stack.Pop();
                if (!hasOperator) return true;
            }
            else stack.Push(c);
        }
        return false;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
