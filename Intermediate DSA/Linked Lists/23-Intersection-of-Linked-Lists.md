# Intersection of Linked Lists

## Problem
Given the heads of two singly linked lists, return the node at which they intersect by reference identity, or `null` if they do not intersect. Equal values alone do not constitute an intersection.

## Approach
Use two pointers that switch to the other list's head upon reaching the end. Both then traverse the same total distance and meet at the intersection or at `null`.

## C# solution
```csharp
public class LinkedListIntersection
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Find(Node first, Node second)
    {
        Node a = first, b = second;
        while (a != b)
        {
            a = a == null ? second : a.Next;
            b = b == null ? first : b.Next;
        }
        return a;
    }
}
```

## Complexity
- Time: `O(n + m)`
- Extra space: `O(1)`
