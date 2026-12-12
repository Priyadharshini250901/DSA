# Reverse a Stack

## Problem
Reverse a stack using recursion without using another collection.

## Approach
Remove the top recursively until empty, then insert each removed item at the bottom of the stack.

## C# solution
```csharp
using System.Collections.Generic;

public class ReverseStack
{
    public static void Reverse(Stack<int> stack)
    {
        if (stack.Count == 0) return;
        int top = stack.Pop();
        Reverse(stack);
        InsertAtBottom(stack, top);
    }

    private static void InsertAtBottom(Stack<int> stack, int value)
    {
        if (stack.Count == 0) { stack.Push(value); return; }
        int top = stack.Pop();
        InsertAtBottom(stack, value);
        stack.Push(top);
    }
}
```

## Complexity
- Time: `O(n²)`
- Extra space: `O(n)` for recursion.
