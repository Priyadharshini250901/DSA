# Evaluate Reverse Polish Notation

## Problem
Evaluate an expression in postfix (Reverse Polish) notation containing integer operands and `+`, `-`, `*`, `/`. Division truncates toward zero.

## Approach
Push operands onto a stack. For each operator, pop the right operand and then the left operand, apply the operator, and push the result.

## C# solution
```csharp
using System;
using System.Collections.Generic;
using System.Globalization;

public class EvaluateRpn
{
    public static int Evaluate(string[] tokens)
    {
        var stack = new Stack<int>();
        foreach (string token in tokens)
        {
            if (int.TryParse(token, NumberStyles.Integer, CultureInfo.InvariantCulture, out int value))
            {
                stack.Push(value);
                continue;
            }
            int right = stack.Pop(), left = stack.Pop();
            switch (token)
            {
                case "+": stack.Push(left + right); break;
                case "-": stack.Push(left - right); break;
                case "*": stack.Push(left * right); break;
                case "/": stack.Push(left / right); break;
                default: throw new ArgumentException("Unsupported token: " + token);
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
