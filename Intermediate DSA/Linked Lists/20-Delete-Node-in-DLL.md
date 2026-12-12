# Delete a Node in a Doubly Linked List

## Problem
Delete a given node from a doubly linked list when its reference is available. Update the head reference if the removed node is the head.

## Approach
Connect the node's predecessor to its successor, updating the head or tail boundary when one side is absent.

## C# solution
```csharp
public class DeleteNodeInDoublyLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Previous, Next;
        public Node(int value) { Value = value; }
    }

    public static void Delete(ref Node head, Node node)
    {
        if (node == null) return;
        if (node.Previous != null) node.Previous.Next = node.Next;
        else if (head == node) head = node.Next;
        if (node.Next != null) node.Next.Previous = node.Previous;
        node.Previous = node.Next = null;
    }
}
```

## Complexity
- Time: `O(1)` when the node reference is known
- Extra space: `O(1)`
