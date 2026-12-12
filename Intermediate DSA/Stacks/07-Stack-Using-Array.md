# Implementing a Stack Using an Array

## Problem
Implement an integer stack with `Push`, `Pop`, `Peek`, and `IsEmpty` using a dynamically resized array.

## Approach
Keep a count of active elements. Push appends at that position, and pop removes the last element. Double capacity when full and shrink when usage becomes sparse.

## C# solution
```csharp
using System;

public class ArrayStack
{
    private int[] values = new int[4];
    public int Count { get; private set; }
    public bool IsEmpty => Count == 0;

    public void Push(int value)
    {
        if (Count == values.Length) Array.Resize(ref values, values.Length * 2);
        values[Count++] = value;
    }

    public int Pop()
    {
        if (IsEmpty) throw new InvalidOperationException("Stack is empty.");
        int value = values[--Count];
        values[Count] = 0;
        if (values.Length > 4 && Count <= values.Length / 4)
            Array.Resize(ref values, values.Length / 2);
        return value;
    }

    public int Peek() => IsEmpty ? throw new InvalidOperationException("Stack is empty.") : values[Count - 1];
}
```

## Complexity
- Push and pop: `O(1)` amortized; `O(n)` when resizing. Peek and empty check: `O(1)`.
- Extra space: `O(n)`
