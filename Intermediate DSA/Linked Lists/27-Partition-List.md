# Partition List

## Problem
Rearrange a singly linked list so that nodes with values less than `x` come before nodes with values greater than or equal to `x`, preserving the relative order within both groups.

## Approach
Build two temporary chains, one for each side of the pivot, then connect them.

## C# solution
```csharp
public class PartitionLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Partition(Node head, int x)
    {
        var lessHead = new Node(0);
        var greaterHead = new Node(0);
        Node less = lessHead, greater = greaterHead;
        while (head != null)
        {
            Node next = head.Next;
            head.Next = null;
            if (head.Value < x) { less.Next = head; less = head; }
            else { greater.Next = head; greater = head; }
            head = next;
        }
        less.Next = greaterHead.Next;
        return lessHead.Next;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)` auxiliary nodes.
