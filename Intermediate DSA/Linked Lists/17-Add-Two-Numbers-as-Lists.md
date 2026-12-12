# Add Two Numbers as Lists

## Problem
Two linked lists represent non-negative integers with one digit per node in reverse order (least significant digit first). Return their sum in the same representation.

## Approach
Add corresponding digits and carry while either list has nodes or a final carry remains.

## C# solution
```csharp
public class AddTwoNumbersAsLists
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static Node Add(Node first, Node second)
    {
        var sentinel = new Node(0);
        Node tail = sentinel;
        int carry = 0;
        while (first != null || second != null || carry != 0)
        {
            int sum = carry + (first == null ? 0 : first.Value) + (second == null ? 0 : second.Value);
            tail.Next = new Node(sum % 10);
            tail = tail.Next;
            carry = sum / 10;
            if (first != null) first = first.Next;
            if (second != null) second = second.Next;
        }
        return sentinel.Next;
    }
}
```

## Complexity
- Time: `O(max(n, m))`
- Extra space: `O(max(n, m))` for the result.
