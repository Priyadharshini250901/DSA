# Insert a Node in a Doubly Linked List

## Problem
Insert a value at a zero-based index in a doubly linked list. Index `0` inserts at the head and index `size` appends at the tail; invalid indices throw.

## Approach
Locate the node currently at the insertion position, then connect the new node to its predecessor and successor while updating head and tail as needed.

## C# solution
```csharp
using System;

public class InsertNodeInDoublyLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Previous, Next;
        public Node(int value) { Value = value; }
    }

    public static Node InsertAt(Node head, int index, int value)
    {
        if (index < 0) throw new ArgumentOutOfRangeException(nameof(index));
        int length = 0;
        for (Node node = head; node != null; node = node.Next) length++;
        if (index > length) throw new ArgumentOutOfRangeException(nameof(index));
        if (index == 0)
        {
            var insertedHead = new Node(value) { Next = head };
            if (head != null) head.Previous = insertedHead;
            return insertedHead;
        }
        Node next = head;
        for (int i = 0; i < index; i++) next = next.Next;
        Node previous = next == null ? head : next.Previous;
        if (next == null)
            while (previous.Next != null) previous = previous.Next;
        var inserted = new Node(value) { Previous = previous, Next = next };
        if (previous != null) previous.Next = inserted;
        if (next != null) next.Previous = inserted;
        return head;
    }
}
```

## Complexity
- Time: `O(n)` to locate the position
- Extra space: `O(1)`
