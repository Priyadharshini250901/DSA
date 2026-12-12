# Reverse Linked List

## Problem
Reverse the links of a singly linked list and return its new head.

## Approach
Iteratively reverse each `Next` pointer using previous, current, and next references, as described in the source.

## C# solution
```csharp
public class ReverseLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Reverse(Node head)
    {
        Node previous = null, current = head;
        while (current != null)
        {
            Node next = current.Next;
            current.Next = previous;
            previous = current;
            current = next;
        }
        return previous;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
