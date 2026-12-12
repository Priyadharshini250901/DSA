# Reverse Link List II

## Problem
Reverse a singly linked list from position `left` through position `right`, inclusive, using 1-based positions. Leave the rest of the list in place.

## Approach
Use a sentinel before the head and repeatedly move the node after the reversal segment's head to the front of the segment.

## C# solution
```csharp
public class ReverseLinkedListII
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node ReverseBetween(Node head, int left, int right)
    {
        if (head == null || left == right) return head;
        var sentinel = new Node(0) { Next = head };
        Node before = sentinel;
        for (int i = 1; i < left; i++) before = before.Next;
        Node segmentTail = before.Next;
        for (int i = 0; i < right - left; i++)
        {
            Node moving = segmentTail.Next;
            segmentTail.Next = moving.Next;
            moving.Next = before.Next;
            before.Next = moving;
        }
        return sentinel.Next;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
