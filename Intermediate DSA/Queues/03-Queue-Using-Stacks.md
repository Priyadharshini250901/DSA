# Queue Using Stacks

## Problem
Implement a FIFO queue supporting enqueue, dequeue, peek, and empty checks using two stacks.

## Approach
Push new values onto an input stack. When the output stack is empty, move all input values to it, reversing their order. Dequeue and peek use the output stack.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class QueueUsingStacks
{
    private readonly Stack<int> incoming = new Stack<int>();
    private readonly Stack<int> outgoing = new Stack<int>();
    public void Enqueue(int value) => incoming.Push(value);
    public bool IsEmpty => incoming.Count == 0 && outgoing.Count == 0;

    private void PrepareOutput()
    {
        if (outgoing.Count != 0) return;
        while (incoming.Count > 0) outgoing.Push(incoming.Pop());
    }
    public int Dequeue()
    {
        PrepareOutput();
        if (outgoing.Count == 0) throw new InvalidOperationException("Queue is empty.");
        return outgoing.Pop();
    }
    public int Peek()
    {
        PrepareOutput();
        if (outgoing.Count == 0) throw new InvalidOperationException("Queue is empty.");
        return outgoing.Peek();
    }
}
```

## Complexity
- Enqueue: `O(1)`; dequeue and peek: `O(1)` amortized, `O(n)` worst case for a transfer.
- Extra space: `O(n)`
