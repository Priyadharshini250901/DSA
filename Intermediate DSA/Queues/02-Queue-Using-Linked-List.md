# Queue Using a Linked List

## Problem
Implement a FIFO queue with `Enqueue`, `Dequeue`, `Peek`, `Count`, and `IsEmpty` using linked nodes.

## Approach
Maintain front and rear references. Insert at the rear and remove at the front; clear both references when the last node is dequeued.

## C# solution
```csharp
using System;

public class LinkedQueue<T>
{
    private sealed class Node
    {
        public T Value;
        public Node Next;
        public Node(T value) { Value = value; }
    }
    private Node front, rear;
    public int Count { get; private set; }
    public bool IsEmpty => front == null;

    public void Enqueue(T value)
    {
        var node = new Node(value);
        if (rear == null) front = rear = node;
        else { rear.Next = node; rear = node; }
        Count++;
    }
    public T Dequeue()
    {
        if (front == null) throw new InvalidOperationException("Queue is empty.");
        T value = front.Value;
        front = front.Next;
        if (front == null) rear = null;
        Count--;
        return value;
    }
    public T Peek() => front == null ? throw new InvalidOperationException("Queue is empty.") : front.Value;
}
```

## Complexity
- Enqueue, dequeue, peek, and empty check: `O(1)`
- Extra space: `O(n)`
