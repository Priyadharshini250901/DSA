# Reverse Individual Words

## Problem
Reverse the characters within each word of a string while keeping the word order and all whitespace in place. The source provides only the title; this common interpretation is assumed.

## Approach
Push each word's characters onto a stack, then pop them into the result when the word ends. Copy whitespace directly.

## C# solution
```csharp
using System.Collections.Generic;
using System.Text;

public class ReverseIndividualWords
{
    public static string ReverseWords(string s)
    {
        if (s == null) return null;
        var result = new StringBuilder(s.Length);
        var word = new Stack<char>();
        foreach (char c in s)
        {
            if (char.IsWhiteSpace(c))
            {
                while (word.Count > 0) result.Append(word.Pop());
                result.Append(c);
            }
            else word.Push(c);
        }
        while (word.Count > 0) result.Append(word.Pop());
        return result.ToString();
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(w)` for the current word, where `w` is its length.
