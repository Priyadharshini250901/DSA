# Merge Two Sorted Lists

## Problem
Merge two ascending singly linked lists into one ascending list by reusing their nodes.

## Approach
Use a sentinel and repeatedly link the smaller current node, then append the remaining suffix.

## C# solution
```csharp
public class MergeTwoSortedLists
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Merge(Node first, Node second)
    {
        var sentinel = new Node(0);
        Node tail = sentinel;
        while (first != null && second != null)
        {
            if (first.Value <= second.Value) { tail.Next = first; first = first.Next; }
            else { tail.Next = second; second = second.Next; }
            tail = tail.Next;
        }
        tail.Next = first ?? second;
        return sentinel.Next;
    }
}
```

## Complexity
- Time: `O(n + m)`
- Extra space: `O(1)`
