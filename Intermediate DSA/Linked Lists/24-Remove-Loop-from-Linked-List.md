# Remove Loop from Linked List

## Problem
Given a singly linked list that may contain a cycle, remove the cycle without losing any nodes in the list.

## Approach
Use Floyd's slow/fast pointers to detect a meeting point. Find the cycle entry, then walk around the cycle to its predecessor and set that node's `Next` to `null`.

## C# solution
```csharp
public class RemoveLoopFromLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static void RemoveLoop(Node head)
    {
        Node slow = head, fast = head;
        do
        {
            if (fast == null || fast.Next == null) return;
            slow = slow.Next;
            fast = fast.Next.Next;
        } while (slow != fast);

        Node entry = head;
        while (entry != slow) { entry = entry.Next; slow = slow.Next; }
        Node last = entry;
        while (last.Next != entry) last = last.Next;
        last.Next = null;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
