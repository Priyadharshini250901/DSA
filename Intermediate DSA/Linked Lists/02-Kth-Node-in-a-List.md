# Kth Node in a List

## Problem
Return the value at position `k` in a singly linked list, using 1-based indexing. Return `null` when `k` is outside the list.

## Approach
Traverse once, counting from one, and stop at the requested position.

## C# solution
```csharp
public class KthNodeInList
{
    public sealed class Node
    {
        public int Value;
        public Node Next;
        public Node(int value) { Value = value; }
    }

    public static int? GetValue(Node head, int k)
    {
        if (k <= 0) return null;
        int position = 1;
        while (head != null)
        {
            if (position == k) return head.Value;
            head = head.Next;
            position++;
        }
        return null;
    }
}
```

## Complexity
- Time: `O(n)`
- Extra space: `O(1)`
