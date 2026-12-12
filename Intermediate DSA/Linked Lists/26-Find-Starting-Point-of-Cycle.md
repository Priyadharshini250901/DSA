# Find Starting Point of Cycle in Linked List

## Problem
Return the first node in a singly linked list's cycle, or `null` if the list has no cycle.

## Approach
First find a meeting point with Floyd's algorithm. Then move one pointer from the head and one from the meeting point one step at a time; their next meeting is the cycle entry.

## C# solution
```csharp
public class CycleStart
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Find(Node head)
    {
        Node slow = head, fast = head;
        do
        {
            if (fast == null || fast.Next == null) return null;
            slow = slow.Next;
            fast = fast.Next.Next;
        } while (slow != fast);

        Node fromHead = head;
        while (fromHead != slow) { fromHead = fromHead.Next; slow = slow.Next; }
        return fromHead;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
