# Remove Nth Node from List End

## Problem
Remove the `n`th node from the end of a singly linked list and return the updated head. Assume `1 <= n <= list length`.

## Approach
Advance a fast pointer `n` nodes ahead of a slow pointer that starts at a sentinel. Move both until fast reaches the end, then bypass the slow pointer's successor.

## C# solution
```csharp
public class RemoveNthFromEnd
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Remove(Node head, int n)
    {
        var sentinel = new Node(0) { Next = head };
        Node fast = sentinel, slow = sentinel;
        for (int i = 0; i < n; i++)
        {
            if (fast.Next == null) return head;
            fast = fast.Next;
        }
        while (fast.Next != null) { fast = fast.Next; slow = slow.Next; }
        slow.Next = slow.Next.Next;
        return sentinel.Next;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
