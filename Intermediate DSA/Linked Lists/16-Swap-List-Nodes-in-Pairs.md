# Swap List Nodes in Pairs

## Problem
Swap every adjacent pair of nodes in a singly linked list by changing links, not node values. Leave a final unpaired node in place.

## Approach
Use a sentinel and relink each pair as second node followed by first node.

## C# solution
```csharp
public class SwapNodesInPairs
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node SwapPairs(Node head)
    {
        var sentinel = new Node(0) { Next = head };
        Node previous = sentinel;
        while (previous.Next != null && previous.Next.Next != null)
        {
            Node first = previous.Next, second = first.Next;
            first.Next = second.Next;
            second.Next = first;
            previous.Next = second;
            previous = first;
        }
        return sentinel.Next;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
