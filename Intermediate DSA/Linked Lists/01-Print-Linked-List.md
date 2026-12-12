# Print Linked List

## Problem
Given the head of a singly linked list, return its node values in traversal order.

## Approach
Walk from the head until `null`, appending each node's value to a result list.

## C# solution
```csharp
using System.Collections.Generic;

public class PrintLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static int[] Values(Node head)
    {
        var result = new List<int>();
        for (Node node = head; node != null; node = node.Next) result.Add(node.Value);
        return result.ToArray();
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(n)` for the returned values.
