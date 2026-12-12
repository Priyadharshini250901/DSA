# Infix to Prefix Conversion

## Problem
Convert a valid infix expression with single-character operands, parentheses, and binary operators `+`, `-`, `*`, `/`, `^` to prefix notation.

## Approach
Reverse the expression, swap parentheses, convert the result to postfix while reversing associativity, then reverse the postfix output.

## C# solution
```csharp
using System;
using System.Collections.Generic;
using System.Text;

public class InfixToPrefix
{
    private static int Precedence(char c) => c == '^' ? 3 : c == '*' || c == '/' ? 2 : 1;
    public static string Convert(string expression)
    {
        var reversed = new StringBuilder();
        for (int i = expression.Length - 1; i >= 0; i--)
        {
            char c = expression[i];
            if (c == '(') reversed.Append(')');
            else if (c == ')') reversed.Append('(');
            else if (!char.IsWhiteSpace(c)) reversed.Append(c);
        }
        var output = new StringBuilder();
        var operators = new Stack<char>();
        foreach (char c in reversed.ToString())
        {
            if (char.IsLetterOrDigit(c)) output.Append(c);
            else if (c == '(') operators.Push(c);
            else if (c == ')')
            {
                while (operators.Count > 0 && operators.Peek() != '(') output.Append(operators.Pop());
                if (operators.Count == 0) throw new ArgumentException("Mismatched parentheses.");
                operators.Pop();
            }
            else
            {
                while (operators.Count > 0 && operators.Peek() != '(' &&
                       (Precedence(operators.Peek()) > Precedence(c) ||
                        (Precedence(operators.Peek()) == Precedence(c) && c == '^')))
                    output.Append(operators.Pop());
                operators.Push(c);
            }
        }
        while (operators.Count > 0)
        {
            char op = operators.Pop();
            if (op == '(') throw new ArgumentException("Mismatched parentheses.");
            output.Append(op);
        }
        char[] prefix = output.ToString().ToCharArray();
        Array.Reverse(prefix);
        return new string(prefix);
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
