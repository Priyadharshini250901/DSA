# Min Stack

## Problem
Design a stack supporting `Push`, `Pop`, `Top`, and retrieving the minimum value, each in constant time.

## Approach
Store each pushed value together with the minimum of all values beneath it, including itself.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class MinStack
{
    private readonly Stack<(int Value, int Minimum)> stack = new Stack<(int, int)>();
    public void Push(int value) =>
        stack.Push((value, stack.Count == 0 ? value : Math.Min(value, stack.Peek().Minimum)));
    public int Pop() => stack.Pop().Value;
    public int Top() => stack.Peek().Value;
    public int GetMin() => stack.Peek().Minimum;
}
```

## Complexity
- Time: `O(1)` per operation
- Extra space: `O(n)`
