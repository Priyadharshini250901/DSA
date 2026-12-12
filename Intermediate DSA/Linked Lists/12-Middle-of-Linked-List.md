# Middle Element of Linked List

## Problem
Return the middle node of a singly linked list. For an even number of nodes, return the second of the two middle nodes.

## Approach
Advance a slow pointer by one node and a fast pointer by two nodes. When fast reaches the end, slow is at the middle.

## C# solution
```csharp
public class MiddleOfLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Middle(Node head)
    {
        Node slow = head, fast = head;
        while (fast != null && fast.Next != null) { slow = slow.Next; fast = fast.Next.Next; }
        return slow;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
