# Remove Duplicates from Sorted List

## Problem
Given a sorted singly linked list, remove repeated values so each distinct value appears once.

## Approach
Compare each node with its successor. Bypass the successor when their values match; otherwise advance.

## C# solution
```csharp
public class RemoveDuplicatesFromSortedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Remove(Node head)
    {
        for (Node current = head; current != null && current.Next != null;)
        {
            if (current.Value == current.Next.Value) current.Next = current.Next.Next;
            else current = current.Next;
        }
        return head;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
