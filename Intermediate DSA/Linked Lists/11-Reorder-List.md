# Reorder List

## Problem
Reorder a list in place from `L0 → L1 → … → Ln` to `L0 → Ln → L1 → Ln-1 → …`.

## Approach
Find the midpoint, reverse the second half, then alternate nodes from each half.

## C# solution
```csharp
public class ReorderLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static void Reorder(Node head)
    {
        if (head == null || head.Next == null) return;
        Node slow = head, fast = head;
        while (fast.Next != null && fast.Next.Next != null) { slow = slow.Next; fast = fast.Next.Next; }
        Node second = slow.Next;
        slow.Next = null;
        Node previous = null;
        while (second != null)
        {
            Node next = second.Next;
            second.Next = previous;
            previous = second;
            second = next;
        }
        Node first = head;
        second = previous;
        while (second != null)
        {
            Node nextFirst = first.Next, nextSecond = second.Next;
            first.Next = second;
            second.Next = nextFirst;
            first = nextFirst;
            second = nextSecond;
        }
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
