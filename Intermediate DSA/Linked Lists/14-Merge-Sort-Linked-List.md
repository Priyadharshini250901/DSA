# Merge Sort in Linked List (Sort List)

## Problem
Sort a singly linked list in ascending order using merge sort.

## Approach
Split the list at its midpoint, recursively sort each half, and merge the two sorted lists.

## C# solution
```csharp
public class MergeSortLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Sort(Node head)
    {
        if (head == null || head.Next == null) return head;
        Node slow = head, fast = head.Next;
        while (fast != null && fast.Next != null) { slow = slow.Next; fast = fast.Next.Next; }
        Node second = slow.Next;
        slow.Next = null;
        return Merge(Sort(head), Sort(second));
    }

    private static Node Merge(Node a, Node b)
    {
        var sentinel = new Node(0);
        Node tail = sentinel;
        while (a != null && b != null)
        {
            if (a.Value <= b.Value) { tail.Next = a; a = a.Next; }
            else { tail.Next = b; b = b.Next; }
            tail = tail.Next;
        }
        tail.Next = a ?? b;
        return sentinel.Next;
    }
}
```

## Complexity
- Time: `O(n log n)`
- Extra space: `O(log n)` recursive stack; merge itself uses `O(1)` nodes.
