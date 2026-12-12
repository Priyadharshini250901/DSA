# K Reverse Linked List

## Problem
Reverse a linked list in consecutive groups of `k` nodes. Following the source's recursive description, reverse the final group even if it contains fewer than `k` nodes.

## Approach
Reverse up to `k` links, then recursively reverse the remainder and connect it to the old group's head.

## C# solution
```csharp
public class KReverseLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node ReverseInGroups(Node head, int k)
    {
        if (k <= 1 || head == null) return head;
        Node previous = null, current = head;
        int count = 0;
        while (current != null && count < k)
        {
            Node next = current.Next;
            current.Next = previous;
            previous = current;
            current = next;
            count++;
        }
        head.Next = ReverseInGroups(current, k);
        return previous;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n/k)` recursive calls.
