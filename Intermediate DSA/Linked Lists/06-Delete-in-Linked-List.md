# Delete in Linked List

## Problem
Delete the node at a zero-based index in a singly linked list and return the updated head. If the index is invalid, return the original list unchanged.

## Approach
Use a sentinel node and bypass the target node from its predecessor.

## C# solution
```csharp
public class DeleteInLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node DeleteAt(Node head, int index)
    {
        if (index < 0) return head;
        var sentinel = new Node(0) { Next = head };
        Node previous = sentinel;
        for (int i = 0; i < index && previous.Next != null; i++) previous = previous.Next;
        if (previous.Next != null) previous.Next = previous.Next.Next;
        return sentinel.Next;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
