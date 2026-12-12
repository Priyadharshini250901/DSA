# Delete Middle Element of a Stack

## Problem
Remove the middle element of a stack without changing the order of the other elements. For even-sized stacks, this solution removes the lower middle (zero-based position `(n - 1) / 2` from the bottom).

## Approach
Pop elements recursively until reaching the chosen middle position, discard it, and push the saved elements back.

## C# solution
```csharp
using System.Collections.Generic;

public class DeleteMiddleElement
{
    public static void Delete(Stack<int> stack)
    {
        if (stack.Count == 0) return;
        DeleteAt(stack, (stack.Count - 1) / 2);
    }

    private static void DeleteAt(Stack<int> stack, int indexFromBottom)
    {
        if (stack.Count - 1 == indexFromBottom) { stack.Pop(); return; }
        int top = stack.Pop();
        DeleteAt(stack, indexFromBottom);
        stack.Push(top);
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)` for the recursive call stack.
