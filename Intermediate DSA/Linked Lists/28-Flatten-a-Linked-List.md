# Flatten a Linked List

## Problem
Each node begins a sorted vertical list through `Bottom`, and the top-level heads are linked through `Next`. Flatten all nodes into one sorted `Bottom` chain. This is the standard sorted-column interpretation assumed for the source heading.

## Approach
Recursively flatten the remaining top-level list, then merge the current sorted column with that flattened chain.

## C# solution
```csharp
public class FlattenLinkedList
{
    public sealed class Node
    {
        public int Value;
        public Node Next, Bottom;
        public Node(int value) { Value = value; }
    }

    public static Node Flatten(Node head)
    {
        if (head == null || head.Next == null) return head;
        Node nextColumn = Flatten(head.Next);
        head.Next = null;
        return Merge(head, nextColumn);
    }

    private static Node Merge(Node first, Node second)
    {
        var sentinel = new Node(0);
        Node tail = sentinel;
        while (first != null && second != null)
        {
            if (first.Value <= second.Value)
            {
                tail.Bottom = first;
                first = first.Bottom;
            }
            else
            {
                tail.Bottom = second;
                second = second.Bottom;
            }
            tail = tail.Bottom;
            tail.Next = null;
        }
        tail.Bottom = first ?? second;
        return sentinel.Bottom;
    }
}
```

## Complexity
- Time: `O(Nk)` worst case for this sequential merge of `N` total nodes across `k` columns.
- Extra space: `O(k)` recursive calls; merge uses `O(1)` auxiliary space.
