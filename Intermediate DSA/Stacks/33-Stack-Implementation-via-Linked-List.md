# Stack Implementation via Linked List

## Problem
Implement a stack with `Push`, `Pop`, `Peek`, and `IsEmpty` using a singly linked list. The source specifies that stack operations should take constant time.

## Approach
Use the list head as the stack top: push inserts at the head and pop removes it.

## C# solution
```csharp
using System;

public class LinkedListStack
{
    private sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value, Node next) { Value = value; Next = next; }
    }
    private Node head;
    public int Count { get; private set; }
    public bool IsEmpty => head == null;

    public void Push(int value)
    {
        head = new Node(value, head);
        Count++;
    }
    public int Pop()
    {
        if (head == null) throw new InvalidOperationException("Stack is empty.");
        int value = head.Value;
        head = head.Next;
        Count--;
        return value;
    }
    public int Peek() => head == null
        ? throw new InvalidOperationException("Stack is empty.")
        : head.Value;
}
```

## Complexity
- Push, pop, peek, and empty check: `O(1)`
- Extra space: `O(n)`
