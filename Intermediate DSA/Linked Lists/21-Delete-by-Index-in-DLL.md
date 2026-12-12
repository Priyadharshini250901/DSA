# Delete by Index in a Doubly Linked List

## Problem
Delete the node at a valid zero-based index from a doubly linked list and return the new head. This index-based operation is distinct from deleting by a known node reference.

## Approach
Maintain the head, tail, and size. Traverse from whichever end is closer, then unlink the target.

## C# solution
```csharp
public class DeleteDoublyLinkedListByIndex
{
    public sealed class Node
    {
        public int Value;
        public Node Previous, Next;
        public Node(int value) { Value = value; }
    }

    public sealed class List
    {
        public Node Head { get; private set; }
        public Node Tail { get; private set; }
        public int Count { get; private set; }

        public void AddLast(int value)
        {
            var node = new Node(value) { Previous = Tail };
            if (Tail == null) Head = node;
            else Tail.Next = node;
            Tail = node;
            Count++;
        }

        public bool DeleteAt(int index)
        {
            if (index < 0 || index >= Count) return false;
            Node target;
            if (index < Count / 2)
            {
                target = Head;
                for (int i = 0; i < index; i++) target = target.Next;
            }
            else
            {
                target = Tail;
                for (int i = Count - 1; i > index; i--) target = target.Previous;
            }
            if (target.Previous == null) Head = target.Next;
            else target.Previous.Next = target.Next;
            if (target.Next == null) Tail = target.Previous;
            else target.Next.Previous = target.Previous;
            Count--;
            return true;
        }
    }
}
```

## Complexity
- Time: `O(min(index, size-index))`
- Extra space: `O(1)`
