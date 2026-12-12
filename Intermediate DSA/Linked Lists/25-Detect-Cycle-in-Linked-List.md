# Linked List Cycle Detection

## Problem
Determine whether a singly linked list contains a cycle.

## Approach
Advance slow and fast pointers by one and two nodes. They meet if and only if a cycle exists.

## C# solution
```csharp
public class DetectLinkedListCycle
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static bool HasCycle(Node head)
    {
        Node slow = head, fast = head;
        while (fast != null && fast.Next != null)
        {
            slow = slow.Next;
            fast = fast.Next.Next;
            if (slow == fast) return true;
        }
        return false;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
