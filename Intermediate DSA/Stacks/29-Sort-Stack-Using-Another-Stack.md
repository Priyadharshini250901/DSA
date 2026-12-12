# Sort Stack Using Another Stack

## Problem
Sort a stack using only one additional stack, so the smallest value is at the top when the method returns.

## Approach
Move each input value into a temporary ordered stack, moving larger temporary values back whenever needed to find the insertion position.

## C# solution
```csharp
using System.Collections.Generic;

public class SortStack
{
    public static void Sort(Stack<int> stack)
    {
        var ordered = new Stack<int>();
        while (stack.Count > 0)
        {
            int value = stack.Pop();
            while (ordered.Count > 0 && ordered.Peek() > value) stack.Push(ordered.Pop());
            ordered.Push(value);
        }
        while (ordered.Count > 0) stack.Push(ordered.Pop());
    }
}
```

## Complexity
- Time: `O(n²)` worst case
- Extra space: `O(n)` for the auxiliary stack.
