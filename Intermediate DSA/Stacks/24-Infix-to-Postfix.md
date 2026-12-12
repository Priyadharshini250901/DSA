# Infix to Postfix Conversion

## Problem
Convert a valid infix expression with single-character operands, parentheses, and binary operators `+`, `-`, `*`, `/`, `^` to postfix notation.

## Approach
Append operands directly. Keep operators on a stack and pop higher-precedence operators (and equal-precedence left-associative operators) before pushing the current operator.

## C# solution
```csharp
using System;
using System.Collections.Generic;
using System.Text;

public class InfixToPostfix
{
    private static int Precedence(char c) => c == '^' ? 3 : c == '*' || c == '/' ? 2 : 1;
    public static string Convert(string expression)
    {
        var output = new StringBuilder();
        var operators = new Stack<char>();
        foreach (char c in expression)
        {
            if (char.IsWhiteSpace(c)) continue;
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
                        (Precedence(operators.Peek()) == Precedence(c) && c != '^')))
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
        return output.ToString();
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
