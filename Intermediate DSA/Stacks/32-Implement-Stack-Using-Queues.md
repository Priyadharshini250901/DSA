# Implement Stack Using Queues

## Problem
Implement a last-in, first-out stack supporting `Push`, `Pop`, `Top`, and `Empty` using a queue.

## Approach
After enqueueing a value, rotate the preceding queue elements behind it. The newest value is then always at the queue front.

## C# solution
```csharp
using System;
using System.Collections.Generic;

public class StackUsingQueue
{
    private readonly Queue<int> queue = new Queue<int>();
    public void Push(int value)
    {
        queue.Enqueue(value);
        for (int i = 1; i < queue.Count; i++) queue.Enqueue(queue.Dequeue());
    }
    public int Pop() => queue.Count == 0 ? throw new InvalidOperationException("Stack is empty.") : queue.Dequeue();
    public int Top() => queue.Count == 0 ? throw new InvalidOperationException("Stack is empty.") : queue.Peek();
    public bool Empty() => queue.Count == 0;
}
```

## Complexity
- Push: `O(n)`; pop, top, empty: `O(1)`
- Extra space: `O(n)`
