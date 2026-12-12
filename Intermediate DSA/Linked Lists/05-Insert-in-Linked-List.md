# Insert in Linked List

## Problem
Insert a value at a zero-based index in a singly linked list. Index `0` inserts at the head; an index equal to the list length inserts at the end. Reject indices outside that range.

## Approach
Use a sentinel node so head insertion follows the same pointer-update logic as other positions.

## C# solution
```csharp
using System;

public class InsertInLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node InsertAt(Node head, int index, int value)
    {
        if (index < 0) throw new ArgumentOutOfRangeException(nameof(index));
        var sentinel = new Node(0) { Next = head };
        Node previous = sentinel;
        for (int i = 0; i < index; i++)
        {
            if (previous.Next == null) throw new ArgumentOutOfRangeException(nameof(index));
            previous = previous.Next;
        }
        previous.Next = new Node(value) { Next = previous.Next };
        return sentinel.Next;
    }
}
```

## Complexity
- Time: `O(n)` to reach the insertion point
- Extra space: `O(1)`
