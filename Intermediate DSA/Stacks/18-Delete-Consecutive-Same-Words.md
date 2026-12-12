# Delete Consecutive Same Words

## Problem
Given a sequence of words, repeatedly delete adjacent equal pairs until no adjacent pair is equal. Return the remaining sequence in its original order.

## Approach
Process words with a stack. If the current word equals the stack top, remove that top; otherwise push the word.

## C# solution
```csharp
using System.Collections.Generic;

public class DeleteConsecutiveSameWords
{
    public static string[] Reduce(string[] words)
    {
        var stack = new Stack<string>();
        foreach (string word in words)
        {
            if (stack.Count > 0 && stack.Peek() == word) stack.Pop();
            else stack.Push(word);
        }
        string[] result = stack.ToArray();
        System.Array.Reverse(result);
        return result;
    }
}
```

## Complexity
- Time: `O(n)` expected
- Extra space: `O(n)`
