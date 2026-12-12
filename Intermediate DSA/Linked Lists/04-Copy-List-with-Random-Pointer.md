# Copy List

## Problem
Deep-copy a list whose nodes each have a `Next` pointer and a `Random` pointer that may refer to any node in the list or `null`. The source describes interleaving copied nodes, then assigning random links and separating the lists.

## Approach
Insert each copy immediately after its original, set each copy's random pointer through the interleaved neighbors, then detach the copied list.

## C# solution
```csharp
public class CopyRandomList
{
    public sealed class Node
    {
        public int Value;
        public Node Next, Random;
        public Node(int value) { Value = value; }
    }

    public static Node Copy(Node head)
    {
        if (head == null) return null;
        for (Node current = head; current != null;)
        {
            Node next = current.Next;
            current.Next = new Node(current.Value) { Next = next };
            current = next;
        }
        for (Node current = head; current != null; current = current.Next.Next)
            current.Next.Random = current.Random == null ? null : current.Random.Next;

        Node copyHead = head.Next;
        for (Node current = head; current != null;)
        {
            Node copy = current.Next;
            current.Next = copy.Next;
            copy.Next = copy.Next == null ? null : copy.Next.Next;
            current = current.Next;
        }
        return copyHead;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)` auxiliary space, excluding the copied nodes.
