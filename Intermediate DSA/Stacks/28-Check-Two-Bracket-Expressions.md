# Check Two Bracket Expressions

## Problem
Given two valid expressions containing lowercase variables, `+`, `-`, and parentheses, determine whether they are equivalent after expanding signs. Assume variables are single lowercase letters.

## Approach
Parse each expression into a variable-to-sign map. A stack tracks the sign inherited from enclosing parentheses; compare the two maps.

## C# solution
```csharp
using System.Collections.Generic;

public class EquivalentBracketExpressions
{
    private static Dictionary<char, int> Signs(string expression)
    {
        var result = new Dictionary<char, int>();
        var contexts = new Stack<int>();
        int context = 1, termSign = 1;
        foreach (char c in expression)
        {
            if (c == '+') termSign = 1;
            else if (c == '-') termSign = -1;
            else if (c == '(')
            {
                contexts.Push(context);
                context *= termSign;
                termSign = 1;
            }
            else if (c == ')')
            {
                context = contexts.Pop();
                termSign = 1;
            }
            else if (char.IsLetter(c))
            {
                int sign = context * termSign;
                result[c] = result.TryGetValue(c, out int old) ? old + sign : sign;
                termSign = 1;
            }
        }
        return result;
    }

    public static bool AreEquivalent(string first, string second)
    {
        var a = Signs(first);
        var b = Signs(second);
        foreach (char variable in "abcdefghijklmnopqrstuvwxyz")
        {
            int x = a.TryGetValue(variable, out int left) ? left : 0;
            int y = b.TryGetValue(variable, out int right) ? right : 0;
            if (x != y) return false;
        }
        return true;
    }
}
```

## Complexity
- Time: `O(n + m)`
- Extra space: `O(u + d)`, for variables and nesting depth.
