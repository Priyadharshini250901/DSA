# Double Character Trouble

## Problem
Repeatedly remove adjacent equal-character pairs from a string until no such pair remains. For example, `"abbaca"` becomes `"ca"`.

## Approach
Use a character stack: if the next character equals the top, pop it; otherwise push the character. This performs all cascading removals in one pass.

## C# solution
```csharp
using System.Collections.Generic;
using System.Text;

public class DoubleCharacterTrouble
{
    public static string Reduce(string s)
    {
        var stack = new Stack<char>();
        foreach (char c in s)
        {
            if (stack.Count > 0 && stack.Peek() == c) stack.Pop();
            else stack.Push(c);
        }
        var result = new StringBuilder();
        foreach (char c in stack) result.Append(c);
        char[] chars = result.ToString().ToCharArray();
        System.Array.Reverse(chars);
        return new string(chars);
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)`
